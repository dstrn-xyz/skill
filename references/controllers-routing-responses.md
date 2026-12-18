# controllers, routing, and responses

controllers and route definitions in dframework follow the framework's integrated conventions rather than express patterns.

## controller design

controllers live in `controllers/` and can be organized in subdirectories. each file exports a default class with action methods. controller dispatch is unchanged and positional: handlers are called with `(req, res)`, so declare only the leading parameters you use. middleware handlers are different: they receive `req`, `res`, and `next` by declared parameter name in any order or subset (parsed once at handler resolution, so `(next)`, `(req, next)`, and `(req, res, next)` all work), with arity fallback when names are unparseable or unrecognized (bound, wrapped, minified, rest, or destructured handlers): two parameters get `(req, next)`, three or more get `(req, res, next)`, and one gets `(req)` unless named `next`. import every model class you reference (models are globals only inside `dstrn tinker` and `dstrn run`), and mark a handler `async` whenever it returns a promise: a sync classified handler that returns a promise throws `DiagnosticError: sync-classified compiled route handler returned a promise and cannot run on the sync path, declare the handler async`. purely synchronous handlers stay sync to avoid unnecessary promise overhead.

```javascript
// controllers/app/UserController.js
import User from '../../models/User.js';

export default class UserController {
  async index(req) {
    const users = await User.paginate(20);
    return render('app.users.index', { users });
  }

  async store(req) {
    const v = validate(req.body, {
      email: 'required|email',
      name: 'required|string|min:2'
    });
    if (v.fails()) {
      return status(422).json({ errors: v.errors() });
    }

    const user = await User.create(req.body);
    return status(201).json({ user });
  }

  async show(req) {
    const user = await User.find(req.params.id);
    if (!user) return abort(404, 'user not found');
    return render('app.users.show', { user });
  }
}
```

## thin controllers, services, lib, and domain config

controllers should only coordinate validated inputs, active record models, `services/`, `jobs/`, and `lib/` builders. avoid bloating controllers or `.d` templates with large static catalogs, transformation pipelines, parsers, or duplicated business workflows:

- `services/`: your primary asset for reusable business and domain logic shared by controllers and background jobs
- `lib/`: pure transformations, parsers, lexers, formatters, view model builders, and non code static text templates (static web files live in `public/`)
- `config/*.js`: structured domain presets and catalogs auto loaded at boot and accessed via `Config.get('catalog.key')`

```javascript
// services/OrderService.js
import Order from '../models/Order.js';
import OrderItem from '../models/OrderItem.js';

export default class OrderService {
  static async place(user, items) {
    return DB.transaction(async () => {
      const order = await Order.create({ user_id: user.id, status: 'pending' });
      for (const item of items) {
        await OrderItem.create({ order_id: order.id, sku: item.sku, qty: item.qty });
      }
      return order;
    });
  }
}

// controllers/OrderController.js
import OrderService from '../services/OrderService.js';
import { buildOrderSummary } from '../lib/orderPresenter.js';

export default class OrderController {
  async store(req) {
    const v = validate(req.body, { items: 'required|array' });
    if (v.fails()) return status(422).json({ errors: v.errors() });

    const tiers = Config.get('pricing.tiers', []);
    const order = await OrderService.place(Auth.user(), req.body.items);
    Job.dispatch('SendOrderReceiptJob', { orderId: order.id });

    return status(201).json({ summary: buildOrderSummary(order, tiers) });
  }
}
```

## response helpers mandate

in dframework, you must return global response helpers from your controller methods. never return raw model instances or plain objects directly, as only response helpers manage headers, status codes, and view rendering. controller actions return response helpers directly within request context.

never use express methods on `res`:

```javascript
// forbidden (express style)
badHandler(req, res) {
  res.status(200).json({ ok: true });
  res.send('hello');
  res.redirect('/home');
}

// required (dframework style)
goodHandler(req) {
  return json({ ok: true });
  return render('home');
  return redirect('/home');
  return back();
  return abort(403, 'unauthorized');
  return status(422).json({ error: 'invalid payload' });
  return stream(async (write, close) => { await write(chunk); close(); });
}
```

### response helpers reference

- `return render('view.name', data)`: compiles `.d` template, injects data, returns html
- `return json(data)`: serializes object, sets application/json content type
- `return redirect(url, code = 302, force = false)`: handles navigation (spa aware); a boolean `code` is treated as the force flag with status 302, so `redirect('/login', true)` forces a client side redirect
- `return back(fallback = '/', code = 302, force = false)`: redirects to previous url using session previous url, falling back to same-origin referer or fallback url
- `return abort(code, message)`: returns structured json error for ajax or error page for browser
- `return status(code).json(data)`: sets http status and returns json
- `return status(code).set('Header', 'val').send(content)`: custom headers and raw body
- `return back().withErrors(v.errors()).withInput(req.body)`: flashes validation errors to view
- `return stream(async (write, close) => { await write(chunk); close(); })`: streams response chunks with automatic backpressure support; `write(chunk)` awaits transport readiness before resolving and `close()` releases the pool

### streaming responses

ideal for proxying large files (audio, video, documents) without buffering the entire payload into memory:

```javascript
// controllers/StreamController.js
import AudioFile from '../models/AudioFile.js';

export default class StreamController {
  async audio(req) {
    const file = await AudioFile.find(req.params.id);
    if (!file) return abort(404);

    const upstream = await fetch(file.url, {
      headers: { range: req.headers['range'] }
    });

    return status(upstream.status)
      .set('accept-ranges', 'bytes')
      .set('content-range', upstream.headers.get('content-range'))
      .type('audio/mpeg')
      .stream(async (write, close) => {
        const reader = upstream.body.getReader();
        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          await write(Buffer.from(value));
        }
        close();
      });
  }
}
```

- if the writer function completes without calling `close()`, the framework automatically ends the response and releases the connection pool
- if the writer throws an error, the response terminates and the pool is released immediately

## request object (req)

the request object is injected into controller and middleware methods:

- `req.body`: parsed json or form fields on mutating requests (post, put, patch, delete)
- `req.query`: parsed query parameters object
- `req.params`: route url parameters (`:id` in route paths), decoded per segment with encoded separators protected (`%2F` and `%5C` stay percent encoded and never become path separators, while `%2E%2E` decodes to `..`), so treat params as untrusted input before any filesystem use. static segments match after per segment decoding, so an encoded spelling such as `/%61bout` matches `/about`, and consecutive slashes are not collapsed.
- `req.input('key', fallback)`: unified input resolver (priority: params > body > query)
- `req.all()`: all unified inputs merged as an object (params > body > query)
- `req.files`: uploaded multipart files (`req.files.fieldName[0]`)
- `req.file('key')`: returns first uploaded file for field name or null
- `req.hasFile('key')`: true if file was uploaded for field name
- `req.cookies`: parsed cookies object
- `req.page`: integer from `?page=` query parameter (defaults to 1)
- `req.isAjax`: true for xhr, fetch, or json accept header
- `req.isSPA`: true for dSPA router requests
- `req.isNative`: true for native mobile or desktop webview requests
- `req.header('name')`: case insensitive header reader
- `req.locale`: active detected locale code
- `req.csrfToken()`: current csrf token for forms and headers
- `req.verifyCsrfToken(token)`: verify a submitted csrf token, returns boolean
- `req.rotateCsrfToken()`: rotate to a fresh csrf token (call after login or privilege changes)
- `await req.ensureBodyParsed()`: explicitly parse the request body and uploaded files before first body access
- `await req.json()`: parsed request body object after ensuring the body is parsed
- `await req.form()`: parsed form body object after ensuring the body is parsed

## middleware registration syntax (no short aliases)

middleware classes live in `middlewares/`. each method acts as an independent handler:

```javascript
// middlewares/AuthMiddleware.js
import Device from '../models/Device.js';

export default class AuthMiddleware {
  async requireAuth(req, res, next) {
    if (!Auth.check()) {
      return redirect('/login', true);
    }
    const devices = await Device.where({ user_id: Auth.user().id, revoked: false }).get();
    return next({ devices });
  }

  requireGuest(req, res, next) {
    if (Auth.check()) {
      return redirect('/dashboard', true);
    }
    return next();
  }
}
```

pass data to downstream controllers and views using `return next({ key: value })` or `return next().with({ key: value })`. any data passed is automatically merged onto `req` and injected into view template scopes. built in request properties (`headers`, `ip`, `isNative`, `isSPA`, `isAjax`, `query`, `cookies`, `page`, `socket`, `trackingId`, `session`, `app`, `res`) are read only, so passing one of them through `next()` throws a diagnostic error; `res` is bound once when the framework creates the response.

### strictly resolved like controllers

middleware is resolved dynamically from `middlewares/` using `ClassName@method` (or `subdir.ClassName@method`). there is no alias registry:

```javascript
// forbidden (short alias string does not exist and will crash)
Route.get('/app', 'AppController@index').middleware('auth');
Route.group({ middleware: ['auth'] }, (r) => {});

// required (explicit ClassName@method syntax)
Route.middleware('AuthMiddleware@requireAuth').get('/app', 'AppController@index');
Route.get('/app', 'AppController@index').middleware('AuthMiddleware@requireAuth');
Route.group({ middleware: ['AuthMiddleware@requireAuth'] }, (r) => {
  r.get('/dashboard', 'DashboardController@index');
});

// inline array syntax (all entries except last are middleware)
Route.get('/profile', ['AuthMiddleware@requireAuth', 'UserProfileController@show']);

// rate limiter instances (RateLimiter: windowMs, max, message, keyGenerator, trustedProxies, maxEntries, headers)
import { RateLimiter } from 'dframework';
const limiter = new RateLimiter({ windowMs: 60000, max: 10, maxEntries: 100000 });
Route.middleware(limiter).post('/login', 'AuthController@login');
```

### normalized view model contract and group middleware

shared `<head>` and chrome partials (navigation bars, sidebars, breadcrumbs, meta tags) must never branch on multiple incompatible controller payload shapes. handle cross cutting request state in a route group middleware and pass one consistent view model structure from every route in that group using `services/` and a shared `lib/` builder:

```javascript
// middlewares/AppChromeMiddleware.js
import { buildChromeViewModel } from '../lib/chromeViewModel.js';

export default class AppChromeMiddleware {
  async attach(req, res, next) {
    const chrome = await buildChromeViewModel({
      user: Auth.user(),
      locale: req.locale,
      activeGroup: 'app'
    });
    return next({ chrome });
  }
}
```

all routes inside the group automatically receive `chrome` in both `req` and `.d` view scope without duplicating query checks or importing other controllers.

## routing system

all `.js` files under `routes/` are auto loaded on boot, recursively and in sorted order, whatever their file name. do not import route files manually.

```javascript
// routes/web.js
Route.get('/', 'HomeController@index').name('home');
Route.get('/users', 'app.UserController@index').name('users.index');
Route.get('/users/:id', 'app.UserController@show').name('users.show');
Route.post('/users', 'app.UserController@store').name('users.store');
Route.put('/users/:id', 'app.UserController@update').name('users.update');
Route.patch('/users/:id', 'app.UserController@patch').name('users.patch');
Route.delete('/users/:id', 'app.UserController@destroy').name('users.destroy');

// route groups with prefix, middleware, domain, basic auth, shield, or csrf
Route.group({ prefix: '/admin', middleware: ['AuthMiddleware@requireAuth', 'admin.AdminMiddleware@requireAdmin'] }, (admin) => {
  admin.get('/dashboard', 'admin.DashboardController@index').name('admin.dashboard');
  admin.post('/settings', 'admin.SettingsController@save').name('admin.settings');
});

// group level shield and csrf deactivation
Route.group({ prefix: '/webhooks', shield: false, csrf: false }, (hooks) => {
  hooks.post('/stripe', 'StripeController@handle');
  hooks.post('/github', 'GitHubController@handle');
});

// standalone shield and csrf group wrappers
Route.shield(false, (r) => {
  r.post('/api/external', 'ExternalController@handle');
});
Route.csrf(false, (r) => {
  r.post('/api/webhook', 'WebhookController@handle');
});

// fluent chainable builders
Route.prefix('/webhooks')
  .shield(false)
  .csrf(false)
  .group((hooks) => {
    hooks.post('/stripe', 'StripeController@handle');
  });

// domain and port binding
Route.domain('api.example.com', (api) => {
  api.get('/health', () => json({ status: 'healthy' }));
});
Route.port(8080, (internal) => {
  internal.get('/metrics', 'MetricsController@export');
});

// head request routes
Route.head('/ping', () => status(200));

// basic auth protection (chainable builder, single route modifier, custom validator, or group callback)
Route.basicAuth('admin', 'secret').get('/metrics', 'MetricsController@export');
Route.get('/secret', 'app.SecretController@show').basicAuth('admin', 'secret');
Route.basicAuth(async (user, pass) => user === 'admin' && pass === 'secret').get('/admin', 'AdminController@index');
Route.basicAuth('admin', 'secret', (group) => {
  group.get('/admin/metrics', 'MetricsController@show');
});

a single function argument to `basicAuth` is always a validator, never a group callback; the group form requires a trailing callback after the credentials or validator, as in the last example above.

// parameter constraints with regex patterns or numeric exact values
Route.get('/users/:id', 'UserController@show').where('id', '[0-9]+');
Route.get('/special/:id', 'UserController@special').where('id', 42);
Route.get('/posts/:year/:slug', 'PostController@show').where({
  year: '^[0-9]{4}$',
  slug: '^[a-z0-9-]+$'
});

// individual route modifier overrides and compiler hints
// dynamic view names are discouraged; use .views([]) so compiler detects locale and layout dependencies
// on mutating routes with .csrf(false) and .shield(false), production compilation skips body parsing unless body access is statically detected; avoid passing req to Model methods, nested destructuring before body/files, or aliasing req before .input()/.all(), or enforce parsing with .profile({ needsBody: true })
Route.post('/webhooks/stripe', 'WebhookController@handle')
  .csrf(false)
  .shield(false)
  .log(true)
  .track(true)
  .views(['webhooks.receipt'])
  .profile({ needsSession: false, needsBody: true });
```

### route naming and matching

- always name routes with `.name('unique.name')`
- generate urls in controllers and views with `route('users.show', { id: user.id })`
- check active route in views or controllers with `routeIs('users.*')`
- a request to a known path with an unsupported method receives `405` with an `Allow` header listing the permitted methods (auto including `HEAD` for `GET` routes, plus `OPTIONS`); an `OPTIONS` request with no explicit `OPTIONS` route receives `204` with the same `Allow` header

### route ordering and format variants

`dframework` treats any segment starting with `:` as a full segment capture in specificity and registration order. suffix routes such as `/docs/:slug.json` treat `slug.json` as the parameter name and shadow or collide with general parameter routes.

a trailing `/*` segment is a catch-all: it matches the rest of the path, including nothing, and the remainder arrives on `req.params['*']` (an empty string when the request path ends at the prefix), so register catch-all routes last, after static and single segment routes under the same prefix. generating a url for a catch-all named route requires the wildcard entry, as in `route('files', { '*': 'a/b.txt' })`:

```javascript
Route.get('/files/*', 'app.FilesController@show');
```

organize routes and route groups strictly by segment specificity and handle format or extension variants inside the controller action:

```javascript
// static paths first
Route.get('/docs/overview', 'DocsController@overview').name('docs.overview');

// single segment params next
Route.get('/docs/:slug', 'DocsController@show').name('docs.show');

// multi segment params last
Route.get('/docs/:section/:slug', 'DocsController@nested').name('docs.nested');
```

```javascript
// controllers/DocsController.js
import DocService from '../services/DocService.js';

export default class DocsController {
  async show(req) {
    const rawSlug = req.params.slug;
    const isJson = rawSlug.endsWith('.json');
    const slug = isJson ? rawSlug.slice(0, -5) : rawSlug;

    const doc = await DocService.findBySlug(slug);
    if (!doc) return abort(404);

    return isJson ? json({ doc }) : render('docs.show', { doc });
  }
}
```

## request input retrieval

use `req.input()` or `req.all()` to access parameters, body data, and query strings with unified priority (params > body > query):

```javascript
// single input with optional fallback
const id = req.input('id');
const search = req.input('q', '');

// correlation id and request snapshot
const trackingId = req.trackingId;
const snapshot = Tracker.capture();

// all merged inputs
const allInputs = req.all(); // or req.input()
```

## input validation

use the global `validate()` helper. rule chains are separated by pipes (`|`).

```javascript
const v = validate(req.body, {
  name: 'required|string|min:3|max:50',
  email: 'required|email',
  role: 'required|in:admin,editor,viewer',
  age: 'nullable|integer|min:18'
});

if (v.fails()) {
  // for api response
  return status(422).json({ errors: v.errors() });

  // for html forms
  return back().withErrors(v.errors()).withInput(req.body);
}
```

the result object also exposes `.passes()`, `.first(field)` for the first message on a field, and `.all()` for the full errors object keyed by field.

validation rules for `min:N` and `max:N` evaluate character length on string values by default. when paired with `number` or `integer` rules (such as `integer|min:18`), the validator evaluates numeric magnitude rather than character count. on array values, `min:N` and `max:N` evaluate element count.

### file validation

pass `req` instead of `req.body` to validate uploaded files:

```javascript
const v = validate(req, {
  avatar: 'file_required|file_size:4mb|file_mimes:jpg,png,webp'
});
```