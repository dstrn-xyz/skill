# globals, facades, and helper functions

dframework attaches core facades, response functions, and utilities to the global scope on startup. you do not need to import these in controllers, routes, views, middlewares, or jobs.

## global facades (never import)

these objects are always available on globalThis:

- `Route`: route registration facade (`Route.get`, `Route.post`, `Route.put`, `Route.patch`, `Route.delete`, `Route.head`, `Route.group`, `Route.prefix`, `Route.middleware`, `Route.shield`, `Route.csrf`, `Route.track`)
- `Socket`: websocket route registration facade (`Socket.on`, `Socket.group`, `Socket.middleware`, `Socket.broadcast`, `Socket.setState`, `Socket.to`, `Socket.toUser`, `Socket.toUserState`, `Socket.toUsers`, `Socket.toUsersState`, `Socket.toSession`, `Socket.toSessionState`, `Socket.guard`, `Socket.toGuardUser`, `Socket.toGuardUserState`, `Socket.toGuardUsers`, `Socket.toGuardUsersState`, `Socket.revokeUser`, `Socket.liveNotify`)
- `DB`: database query builder and connection facade (`DB.table`, `DB.query`, `DB.insert`, `DB.transaction`, `DB.inTransaction`, `DB.transactionDepth`)
- `Auth`: user authentication facade; synchronous readers `Auth.check()`, `Auth.user()`, `Auth.id()`, and `Auth.guard('admin')` (the guard instance `user()`/`check()`/`id()` are synchronous too), and async mutators that must be awaited: `await Auth.login(user, data, perm)`, `await Auth.logout()`, `await Auth.flush()` (guard instance `login()`/`logout()` are async as well)
- `Session`: session storage facade; every method except `Session.id()` is async and must be awaited: `await Session.get(key, fallback)`, `await Session.set(key, value)`, `await Session.put(key, value)`, `await Session.has(key)`, `await Session.flash(key, value)`, `await Session.forget(key)`, `await Session.flush()`, `await Session.permanent(key, value)`, `await Session.all()`, `await Session.regenerate(preserveData?)`; only `Session.id(newId?)` is synchronous. an unawaited `Auth.login()` races session regeneration and persistence against the response, and an unawaited `Session.get()` yields a promise instead of the stored value
- `Job`: background queue facade (`Job.dispatch('JobName', payload, { delay, retry, tries, timeout, backoff, queue })`)
- `Log`: application logging facade (`Log.debug`, `Log.info`, `Log.warn`, `Log.error`, `Log.table`)
- `Config`: configuration facade (`Config.get('app.key', default)`, `Config.get('storage.default', 'public')`, `Config.get('socket.maxPayload', 1)`, `Config.has('app.key')`, `Config.register(name, config)`)
- `Storage`: file system storage facade (`Storage.disk('name')`, `Storage.put(path, data)`, `Storage.get(path)`, `Storage.delete(path)`, `Storage.exists(path)`, `Storage.path(path)`, `Storage.move(from, to)`, `Storage.copy(from, to)`)
- `Tracker`: request and telemetry tracking facade (`Tracker.sink`, `Tracker.capture(err, status)`, `Tracker.hasSinks`, `Tracker.drain`, `Tracker.export`)
- `Mail`: mail transport and template rendering facade (`Mail.to(recipient).send(view, data)`, `Mail.to(recipient).queue(view, data)`, `Mail.send(message)`, `Mail.raw(text)`, `Mail.mailer(name)`)
- `app(key)`: application instance helper (`app()`, `app('db')`, `app('logger')`, `app('env')`)

```javascript
// good (in any controller, middleware, or job)
const user = Auth.user();
const admin = Auth.guard('admin').user();
await Auth.login(user);
await Session.set('theme', 'dark');
const theme = await Session.get('theme');
const setting = Config.get('app.env');
Log.info('user action registered', { id: user?.id });
Job.dispatch('SendEmailJob', { userId: 1 }, { timeout: 30000, tries: 3 });
```

### session and authentication lifecycle distinction

- `await Session.flush()`: destroys the active session and removes all stored data (including authentication credentials)
- `await Auth.logout()` or `await Auth.flush()`: destroys the authenticated user context, clears authentication cookies and guard sessions, and immediately revokes authorization across active websocket clients

### session drivers and stealth sessions

dframework supports `memory`, `database`, and `stealth` drivers configured in `config/session.js`.

- `stealth`: completely stateless on the server side. the session payload is encrypted with aes 256 gcm via `Hash.encrypt` using `APP_KEY` and transmitted entirely within the client session cookie. zero database lookups, zero server memory consumption, and zero garbage collection sweeps.
- size constraint: because the entire encrypted payload resides in the cookie, session data must remain small (under the standard 4kb cookie header limit).
- sliding expiration: expiration timestamp is sealed inside the encrypted payload and automatically refreshed on session save.
- cookie security defaults: `secure` is automatic when unset or empty (secure outside local environments, insecure in local), httpOnly defaults true, sameSite defaults Lax. string 'true'/'false' env values are parsed as booleans.

### auth guards configuration

`Auth.guard(name)` examples depend on `config/auth.js`. configure `auth.default` (defaults to `'web'`) and one entry per guard under `auth.guards`; each entry is either an object `{ model, sessionKey }` or a bare string naming the model class, and `sessionKey` is optional (when omitted it derives as `userId` for the `web`/default guard and `<guardName>Id` for any other guard):

```javascript
// config/auth.js
export default {
  default: 'web',
  guards: {
    web: { model: 'User', sessionKey: 'userId' },
    admin: { model: 'Admin', sessionKey: 'adminId' },
  },
};
```

calling `Auth.guard('admin')` (or logging in on a guard) when that guard is not configured under `auth.guards` throws a diagnostic error naming the configured guards, so never reference a guard in code before adding it here.

### mail transport configuration

`Mail` delivery depends on `config/mail.js`. set `mail.default` to a mailer name, define that mailer under `mail.mailers.<name>`, and set its `mailers.<name>.transport` to one of `log`, `smtp`, `ses`, or `webhook` (an unsupported transport for the default mailer fails boot validation). the smtp transport reads `host`, `port`, `encryption`, `username`, and `password` from its mailer entry; ses reads `region`, `key`, `secret`, and optional `endpoint`; webhook reads `url` and optional `headers`:

```javascript
// config/mail.js
import { Env } from 'dframework';

export default {
  default: Env.value('MAIL_MAILER', 'log'),
  mailers: {
    log: { transport: 'log' },
    smtp: {
      transport: 'smtp',
      host: Env.value('MAIL_HOST', '127.0.0.1'),
      port: Env.value('MAIL_PORT', 587),
      encryption: Env.value('MAIL_ENCRYPTION', 'tls'),
      username: Env.value('MAIL_USERNAME'),
      password: Env.value('MAIL_PASSWORD'),
    },
  },
};
```

when `mail.default` is absent it resolves to the `log` mailer (the same resolution as having no mail configuration at all), and unless a `mailers.log` entry defines a different `transport`, that mailer uses the log transport and nothing is delivered: `Mail.to(...).send(...)` still resolves after writing the message to the log, so mail appears to work while never sending. a top level `transport` key in `config/mail.js` is never read; always set `mail.default` plus `mailers.<name>.transport` explicitly and confirm the resolved mailer is not `log` outside local development.

## global response helpers (never import)

only call these from within request context (controllers, middlewares, socket handlers):

- `render(viewPath, data)`: compiles and sends `.d` view template
- `json(data)`: sends json response (`application/json; charset=utf-8`)
- `redirect(url, code = 302, force = false)`: navigates to url (spa aware, blocks cross origin); a boolean `code` is treated as the force flag with status 302, so `redirect('/login', true)` forces a client side redirect
- `back(fallback = '/', code = 302, force = false)`: redirects to previous url using session previous url, falling back to same-origin referer or fallback url
- `abort(code, message)`: halts execution and sends http error (json for ajax, html for browser)
- `status(code)`: sets status code and returns chainable builder (`status(422).json({ error: 'invalid' })`)
- `cookie(name, value, options)`: sets response cookie (supports `maxAge` in seconds and `sameSite` as `'lax'`, `'strict'`, `'none'`, or boolean)
- `stream(writer)`: streams response chunks with backpressure handling (writer signature: `(write, close) => void`, sync or async)

## global url and routing helpers

- `route('name', params)`: generates url from named route with parameter substitution
- `routeIs('name', params)`: checks if active route matches name or pattern (supports wildcards like `'admin.*'`)
- `url('/path/:id', { id: 10 })`: builds path with parameter substitution
- `asset('css/app.css')`: returns root relative asset url
- `storage('avatars/user.jpg')`: returns web accessible storage url
- `emptyImage()`: returns a 1x1 transparent gif data uri placeholder
- `old('fieldName', default)`: reads flashed input from previous request in templates

## global validation and sanitization helpers

- `validate(dataOrReq, rules, customMessages)`: validates input and returns result object with `.passes()`, `.fails()`, `.errors()`, `.first(field)`, `.all()` (full errors object keyed by field)
- `sanitizeBody(data, fieldDefs)`: casts raw fields according to type definitions; `fieldDefs` is an array of `{ name, type }` objects with `type` one of `number`, `integer`, `boolean`, `array`, `json` (any other type passes the raw value through), e.g. `sanitizeBody(req.body, [{ name: 'age', type: 'integer' }, { name: 'price', type: 'number' }, { name: 'active', type: 'boolean' }])`; fields that are missing or `null` in the data are omitted from the result, and `number` / `integer` / `boolean` values that fail conversion are omitted rather than coerced

## global translation and ruby helpers

- `t('file.key', params, fallback)`: async translation lookup from `lang/{locale}/{file}.json` with parameter interpolation, furigana parsing, and escaping (resolves request context automatically; compiled `@t` views use the same lookup)
- `ruby(base, reading)`: returns html ruby tag or parses inline bracket format (`'日本[にほん]語'`)
- `await cleanupTranslationWatchers()`: closes all translation dictionary file watchers and clears the translation cache; it is registered lazily the first time a watcher is created (local environments only, after a dictionary loads successfully), runs when the application closes or when called manually, and is never registered outside local environments

## global object and array utilities

- `get(obj, 'a.b.c', default)`: safe nested property read via dot notation
- `set(obj, 'a.b.c', value)`: safe nested property write (creates intermediate objects)
- `has(obj, 'a.b.c')`: checks existence of nested key
- `forget(obj, 'a.b.c')`: deletes nested property
- `pluck(arr, 'key')`: extracts property from array of objects into flat array
- `merge(...objects)`: deep recursive merge of objects and concatenation of arrays
- `arrayFirst(arr, predicate)`: returns first matching item or undefined
- `arrayLast(arr, predicate)`: returns last matching item or undefined
- `move(listOrStr, from, to)`: non mutating index move
- `remove(listOrStr, index)`: non mutating item removal
- `replace(listOrStr, index, val)`: non mutating replacement
- `limit(listOrStr, maxLen)`: slices list or string to max length
- `uniquify(listOrStr)`: removes duplicates

## global type and value checks

- `isEmpty(val)`: returns true for `undefined`, `null`, `''`, `[]`, `{}`
- `isString(val)`, `isNumber(val)`, `isInteger(val)`, `isBoolean(val)`, `isArray(val)`, `isObject(val)`, `isFunction(val)`
- `isUndefined(val)`, `isNull(val)`
- `random(min, max)`: inclusive random integer
- `now()`: current timestamp in iso format
- `formatTime(s)`: formats seconds into mm:ss
- `formatDate(date, includeTime = true)`: formats date into YYYY-MM-DD or YYYY-MM-DD HH:mm:ss in utc
- `localizeDate(date, includeTime = true, locale = null, timezone = null)`: formats date in current or specified timezone and locale
- `escapeHtml(val)`: escapes html special characters
- `escapeJs(val)`: escapes javascript string and template literal special characters

## explicit imports from 'dframework'

these classes and utilities commonly need explicit import (the list is not exhaustive). user models are explicit default imports from their file under `models/` (e.g. `import User from '../models/User.js'`) in every controller, service, job, middleware, and route file that uses them; model globals exist only inside `dstrn tinker` and `dstrn run` console contexts. env file selection is deterministic via `Env.resolveEnvFile`: `APP_ENV=testing` loads only `.env.testing`, every other environment loads only `.env`, and there is no fallback chain between the two:

```javascript
import { Model } from 'dframework';          // for models/
import { App } from 'dframework';            // for custom application wiring
import { Database } from 'dframework';       // for explicit database instances outside the global DB facade
import { Request } from 'dframework';        // for instanceof checks on request objects
import { Router } from 'dframework';         // for custom router wiring
import { Queue } from 'dframework';          // for custom queue wiring
import { Schema } from 'dframework';         // schema builder proxy bound to the active database
import { version } from 'dframework';        // version() returns the framework version string
import { Factory, fake } from 'dframework';  // for database/factories/ and seeders
import { Paginator } from 'dframework';      // for manual pagination construction
import { RateLimiter } from 'dframework';    // for rate limiting middleware
import { DiagnosticError } from 'dframework'; // for throwing framework-style errors with tips
import { ErrorHandler } from 'dframework';   // for custom error rendering wiring
import { Response } from 'dframework';       // for instanceof checks on response objects
import { Scheduler } from 'dframework';      // only for custom scheduler wiring; console/Schedule.js receives an injected scheduler instance and never imports this
import { ShieldGuard } from 'dframework';    // for shield configuration and verification helpers
import { Hash } from 'dframework';           // for manual bcrypt verify or make
import { Locale } from 'dframework';         // for Locale.set / Locale.get
import { Inflector } from 'dframework';      // for pluralize, snakeCase, pascalCase, inferTableName
import { Env } from 'dframework';            // for config/*.js reading and Env.parseBoolean(value, fallback) for env text booleans
import { SqlHelpers } from 'dframework';     // for raw SQL literals like NOW()
import { RequestContext } from 'dframework'; // for accessing req outside controllers
import { test, describe, it, assert, Tester, browse } from 'dframework/testing'; // for application testing in tests/ (Tester is also available on globalThis)
```