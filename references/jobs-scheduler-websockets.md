# background jobs, scheduler, and websockets

dframework includes integrated asynchronous infrastructure with zero external daemon requirements like redis or celery.

## background jobs (worker threads)

jobs live in `jobs/` and execute in dedicated background worker threads.

```javascript
// jobs/SendWelcomeEmailJob.js
import User from '../models/User.js';

export default class SendWelcomeEmailJob {
  static timeout = 30000;
  static tries = 3;
  static backoff = 1000;

  async handle(payload) {
    const user = await User.find(payload.userId);
    if (!user) return;

    await Mail.to(user.email)
      .subject('welcome to the platform')
      .send('emails.welcome', { name: user.name });
  }
}
```

### dispatching jobs

use the global `Job` facade from anywhere (controllers, middlewares, socket handlers, commands):

```javascript
// in a controller
Job.dispatch('SendWelcomeEmailJob', { userId: user.id }, { delay: 60, retry: 3 });
```

- class level configuration: jobs can define static `timeout`, `tries`, and `backoff` directly on the class; options passed to `Job.dispatch()` override class defaults
- payload must be json serializable (pass record ids instead of large active record model instances)
- options parameter supports `delay` (seconds until available), `retry` (alias for tries, default 1), `tries` (max retry count, default 1), `timeout` (milliseconds, default 60000), `backoff` (exponential backoff base in ms), `queue` (queue channel name, default 'default'), `trackingId` (correlation uuid), and `log` (boolean to force production lifecycle logging)
- queue drivers: supports `sync` (runs directly in process), `memory` (worker thread pool in memory), and `database` (persists to `jobs` and `failed_jobs` tables with atomic reservations and automatic retries)
- `sync` driver timeout: the same timeout resolution applies on the `sync` driver, including the 60000 ms default when no timeout is configured for the job; dispatch rejects when the timeout expires and the handler promise is abandoned with a noop catch attached, so a late rejection cannot crash the process; abandoning does not cancel the handler, which may keep running in process
- request correlation: jobs dispatched from tracked requests (`.track()` or global tracking) automatically inherit `trackingId`, exposed as `this.trackingId` and `this.requestId` on the job instance; all logs emitted via `Log.info()` or `Log.error()` inside the job handler are automatically tagged with `[<trackingId>]`
- route logging matrix: routes marked with `.log()` promote job dispatch and completion logs to `info` level; routes marked with both `.track()` and `.log()` output dispatch and completion logs at `info` level with the `[<trackingId>]` correlation tag
- persistent worker pool: worker threads are created lazily on the first dispatch and idle in the pool for reuse; there is no boot time scan of `jobs/` that warms them
- persistent workers remain alive across sequential jobs to eliminate thread creation and database connection overhead
- `Socket.broadcast()` and `Socket.setState()` called inside jobs are automatically relayed to the main process websocket server via internal IPC
- configure worker pool settings in `config/app.js` via `queue.maxWorkers` (default 4; `0` pauses dispatch, so no workers spawn and queued work waits until capacity returns or the driver closes), `queue.timeout` (default 60000), `queue.bootstrapTimeout` (default 30000), and `queue.shutdownTimeout` (default 30000)
- dedicated worker process: run `dstrn queue:work` to process queued background jobs as a daemon (supports `--queue=name`, `--driver=database`, and `--once`)
- queue status inspection: run `dstrn queue:status` to inspect worker pool health, pending/reserved/retrying/failed counts, and backoff delays (supports `--queue=`, `--driver=`, and `--json`)
- queue lifecycle events: drivers emit `job:completed`, `job:failed`, and `job:retry` (with `{ job, error, attempt, delay }`) forwarded through the queue instance

### broadcasting from jobs

jobs can dispatch real time websocket events or update client component state using the global `Socket` facade:

```javascript
// jobs/ExportReportJob.js
export default class ExportReportJob {
  async handle(payload) {
    Socket.broadcast('export:progress', { percent: 50 });
    const report = await this.generate(payload.reportId);
    Socket.broadcast('export:ready', { url: report.url });
    Socket.setState('#export-status', { ready: true });
  }
}
```

### job isolation and shared logic

jobs exist strictly for offloading heavy background work onto worker threads and easing load on the main thread:

- prefer jobs that return results and keep jobs as focused worker entrypoints containing internal step logic or calling reusable logic in `services/` classes and `lib/` builders
- dispatching another job from inside a job is supported: in a worker thread the global `Job` facade relays the dispatch to the parent process queue (and with the `sync` driver it dispatches in process), so `Job.dispatch()` inside `handle()` works; use it deliberately for visible fan out or sequencing, and coordinate longer chains from a controller, `services/` class, or `console/Schedule.js` when the flow must stay visible at the call site
- never import other job classes directly; dispatch by name via `Job.dispatch()`

```javascript
// jobs/BuildInvoicePdfJob.js
import InvoiceService from '../services/InvoiceService.js';
import { formatInvoiceLines } from '../lib/invoiceFormatter.js';

export default class BuildInvoicePdfJob {
  async handle(payload) {
    const invoice = await InvoiceService.loadWithItems(payload.invoiceId);
    const lines = formatInvoiceLines(invoice);
    await InvoiceService.renderAndStorePdf(invoice, lines);
  }
}
```

## task scheduler

scheduled tasks are defined in `console/Schedule.js`. the scheduler starts automatically with the server.

```javascript
// console/Schedule.js
export default function (scheduler) {
  // schedule command classes from console/commands/ (supports Name.js and NameCommand.js)
  scheduler.command('PruneExpiredSessions').hourly();
  scheduler.command('GenerateDailyReport').args(['--format=pdf']).daily();

  // schedule inline closures
  scheduler.command(async () => {
    await DB.table('logs').where('created_at', '<', new Date(Date.now() - 30 * 86400000)).delete();
  }).weekly();
}
```

### frequency methods

- `everyMinute()` (60s)
- `everyFiveMinutes()` (5m)
- `everyTenMinutes()` (10m)
- `everyFifteenMinutes()` (15m)
- `everyThirtyMinutes()` (30m)
- `hourly()` (1h)
- `daily()` (24h)
- `weekly()` (7d)
- `every(ms)` (custom milliseconds)

### command classes (scheduler tasks)

developers cannot define new top level `dstrn` cli commands. instead, command classes live in `console/commands/` and represent scheduler tasks that can be scheduled or run manually:

```javascript
// console/commands/PruneExpiredSessionsCommand.js
export default class PruneExpiredSessionsCommand {
  async handle(args, options) {
    const isDryRun = this.hasOption('dry-run');
    const batch = parseInt(this.option('batch', 500), 10);
    const table = this.argument(0, 'sessions');

    const count = await DB.table(table).where('expires_at', '<', new Date()).delete();
    Log.info('pruned expired sessions', { count, batch, isDryRun });
  }
}
```

- scheduled in `console/Schedule.js` (supports chainable `.args(['--option', 'val'])`)
- run manually from CLI: `dstrn run PruneExpiredSessions [args]` (resolves both `${name}.js` and `${name}Command.js`, supports `--key value`, `--key=value`, boolean flags, and positional args accessible via `this.option()`, `this.hasOption()`, and `this.argument()`)
- inspect schedule from CLI: `dstrn schedule:list [--json]` displays registered tasks, interval expressions, next runs, and last exit statuses
- `scheduler.run(name)` runs one registered task once without arming the recurring scheduler; it resolves `true` when the task executed and `false` when skipped because the task was already running

## websockets (socket router)

socket events are defined in `routes/wire.js` using the global `Socket` facade.

```javascript
// routes/wire.js
import Message from '../models/Message.js';

Socket.on('ping', () => json({ pong: true }));

// group with authentication middleware
Socket.group({ middleware: ['AuthMiddleware@requireAuth'] }, (auth) => {
  auth.on('chat:message', async (req) => {
    const message = await Message.create({
      user_id: Auth.user().id,
      content: req.body.content
    });

    // broadcast to all clients except current connection
    Socket.broadcast('chat:new', {
      id: message.id,
      user: Auth.user().name,
      content: message.content
    }, req.ws);

    return json({ success: true });
  }).targets(['#chat-messages']);
});
```

- `req` in socket handlers contains session data, cookies, and `Auth.user()`
- `.targets(['#selector'])` enforces that client morph updates are only applied to authorized dom targets
- `Socket.toUser(userId, event, data)` / `Socket.toUserState(userId, target, state)` / `Socket.toUser(userId).emit(event, data)` targets a specific user across connections
- `Socket.toUsers([id1, id2], event, data)` / `Socket.toUsersState([id1, id2], target, state)` targets multiple users
- `Socket.toSession(sessionId, event, data)` / `Socket.toSessionState(sessionId, target, state)` targets a specific session id
- `Socket.to(ws, event, data)` / `Socket.to(ws).emit(event, data)` targets a specific connection instance directly
- `Socket.guard(guard).toUser(userId, event, data)` / `Socket.guard(guard).toUsers([id1, id2], event, data)` scopes dispatch to an authentication guard
- `Socket.toGuardUser(guard, userId, event, data)` / `Socket.toGuardUserState(guard, userId, target, state)` targets a specific user on a named guard
- `Socket.toGuardUsers(guard, [id1, id2], event, data)` / `Socket.toGuardUsersState(guard, [id1, id2], target, state)` targets multiple users on a named guard
- `Socket.revokeUser(userOrId, guardName)` revokes authentication state across active websocket connections for a user
- targeted by id socket methods (`toUser`, `toUsers`, `toSession`, the guard variants, `revokeUser`, and their state counterparts) called inside jobs are automatically relayed to the main process via IPC; `Socket.to(socketId, event, data)` is relayed the same way from job workers, while `Socket.to(ws, event, data)` targets a live socket instance directly in the main process only (a live instance cannot cross into a worker; pass the socket id instead)