# globals, facades, and helper functions

dframework attaches core facades, response functions, and utilities to the global scope on startup. you do not need to import these in controllers, routes, views, middlewares, or jobs.

## global facades (never import)

these objects are always available on globalThis:

- `Route`: route registration facade (`Route.get`, `Route.post`, `Route.put`, `Route.patch`, `Route.delete`, `Route.head`, `Route.group`, `Route.prefix`, `Route.middleware`, `Route.shield`, `Route.csrf`, `Route.track`)
- `Socket`: websocket route registration facade (`Socket.on`, `Socket.group`, `Socket.middleware`, `Socket.broadcast`, `Socket.setState`, `Socket.to`, `Socket.toUser`, `Socket.toUserState`, `Socket.toUsers`, `Socket.toUsersState`, `Socket.toSession`, `Socket.toSessionState`, `Socket.guard`, `Socket.toGuardUser`, `Socket.toGuardUserState`, `Socket.toGuardUsers`, `Socket.toGuardUsersState`, `Socket.revokeUser`, `Socket.liveNotify`)
- `DB`: database query builder and connection facade (`DB.table`, `DB.query`, `DB.insert`, `DB.transaction`, `DB.inTransaction`, `DB.transactionDepth`)
- `Auth`: user authentication facade (`Auth.check()`, `Auth.user()`, `Auth.id()`, `Auth.guard('admin')`, `Auth.login(user, data, perm)`, `Auth.logout()`, `Auth.flush()`)
- `Session`: session storage facade (`Session.get()`, `Session.set()`, `Session.has()`, `Session.flash()`, `Session.forget()`, `Session.flush()`, `Session.permanent()`, `Session.id()`, `Session.regenerate()`)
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
const setting = Config.get('app.env');
Log.info('user action registered', { id: user?.id });
Job.dispatch('SendEmailJob', { userId: 1 }, { timeout: 30000, tries: 3 });
```

### session and authentication lifecycle distinction

- `Session.flush()`: destroys the active session and removes all stored data (including authentication credentials)
- `Auth.logout()` or `Auth.flush()`: destroys the authenticated user context, clears authentication cookies and guard sessions, and immediately revokes authorization across active websocket clients

### session drivers and stealth sessions

dframework supports `memory`, `database`, and `stealth` drivers configured in `config/session.js`.

- `stealth`: completely stateless on the server side. the session payload is encrypted with aes 256 gcm via `Hash.encrypt` using `APP_KEY` and transmitted entirely within the client session cookie. zero database lookups, zero server memory consumption, and zero garbage collection sweeps.
- size constraint: because the entire encrypted payload resides in the cookie, session data must remain small (under the standard 4kb cookie header limit).
- sliding expiration: expiration timestamp is sealed inside the encrypted payload and automatically refreshed on session save.

## global response helpers (never import)

only call these from within request context (controllers, middlewares, socket handlers):

- `render(viewPath, data)`: compiles and sends `.d` view template
- `json(data)`: sends json response (`application/json; charset=utf-8`)
- `redirect(url, code = 302, force = false)`: navigates to url (spa aware, blocks cross origin)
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

- `validate(dataOrReq, rules, customMessages)`: validates input and returns result object with `.passes()`, `.fails()`, `.errors()`, `.first(field)`
- `sanitizeBody(data, fieldDefs)`: casts raw fields according to type definitions (`number`, `integer`, `boolean`, `array`, `json`)

## global translation and ruby helpers

- `t('file.key', params, fallback)`: async translation lookup from `lang/{locale}/{file}.json` with parameter interpolation and furigana parsing (resolves request context automatically)
- `ruby(base, reading)`: returns html ruby tag or parses inline bracket format (`'日本[にほん]語'`)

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

only these classes and utilities need explicit import:

```javascript
import { Model } from 'dframework';          // for models/
import { Factory, fake } from 'dframework';  // for database/factories/ and seeders
import { Paginator } from 'dframework';      // for manual pagination construction
import { StorageDisk } from 'dframework';    // for custom disk instances
import { RateLimiter } from 'dframework';    // for rate limiting middleware
import { Hash } from 'dframework';           // for manual bcrypt verify or make
import { Locale } from 'dframework';         // for Locale.set / Locale.get
import { Inflector } from 'dframework';      // for pluralize, snakeCase, pascalCase, inferTableName
import { Env } from 'dframework';            // for config/*.js reading
import { SqlHelpers } from 'dframework';     // for raw SQL literals like NOW()
import { RequestContext } from 'dframework'; // for accessing req outside controllers
import { test, describe, it, assert, Tester, browse } from 'dframework/testing'; // for application testing in tests/ (Tester is also available on globalThis)
```