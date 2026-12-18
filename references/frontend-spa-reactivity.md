# frontend, dspa, and reactivity

dframework provides an integrated frontend stack: compiled custom utility CSS (`dstrn.css`), the `dSPA` client router, WebSocket reactivity (`d-wire` and `d-live`), built in custom web components, and the `dComponent` reactive element base class.

## utility css classes (dstrn.css)

dframework provides its own custom compiled utility classes. do not assume tailwind or bootstrap classes exist. the `dstrn.css` and `dstrn.js` bundles are regenerated automatically by the runtime watcher whenever changes in `public/css/components/` or `public/js/components/` are detected.

elements with `btn` and `btn-` classes have inline-flex layout, alignment, padding, and border radius built in. do not add redundant flex, padding, or border radius utility classes to buttons.

### layout and flex

- flex container: `.flex-row`, `.flex-column`, `.flex-center`, `.flex-wrap`, `.flex-1`, `.flex-auto`, `.flex-none`
- alignment: `.justify-start`, `.justify-center`, `.justify-end`, `.justify-between`, `.justify-around`, `.justify-evenly`
- items: `.align-start`, `.align-center`, `.align-end`, `.align-stretch`, `.align-baseline`
- grid: `.grid-center`, `.grid-2`, `.grid-3`, `.grid-4`, `.grid-auto`, `.col-span-1` through `.col-span-4`, `.col-span-full`
- position: `.relative`, `.absolute`, `.fixed`, `.sticky`, `.inset-0`, `.absolute-center`, `.absolute-fill`

### spacing and sizing

- padding: `.p-0`, `.p-05`, `.p-1`, `.p-15`, `.p-2`, `.p-3`, `.px-1`, `.py-2`, `.pt-1`, `.pb-1` (extended scale `0`, `01` through `09`, `1`, `125`, `15`, `175`, `2`, `25`, `3`..`10`)
- margin: `.m-0`, `.m-auto`, `.mx-auto`, `.my-1`, `.mt-2`, `.mb-2`, `.ml-auto` (same scale + auto)
- gap: `.g-05`, `.g-1`, `.g-15`, `.g-2`, `.g-3`, `.gx-1` (column gap), `.gy-1` (row gap)
- width: `.w-100` (100%), `.w-50`, `.w-auto`, `.w-100vw`, `.w-1em`, `.min-w-0`, `.max-w-100` (percent, svh, vw, em, keywords)
- height: `.h-100` (100%), `.h-100svh`, `.h-2em`, `.min-h-100svh`, `.h-auto` (percent, svh, vw, em, keywords)

### typography and appearance

- size: `.fs-08`, `.fs-1`, `.fs-12`, `.fs-15`, `.fs-2`, `.fs-3`
- weight: `.fw-400`, `.fw-500`, `.fw-600`, `.bold` (`fw-700`), `.thin` (`fw-300`)
- alignment: `.text-left`, `.text-center`, `.text-right`
- text wrap: `.truncate`, `.overflow-ellipsis`, `.break-words`
- radius: `.bdr-05`, `.bdr-1`, `.bdr-2`, `.bdr-circle`
- opacity: `.opacity-05`, `.opacity-10`, `.opacity-50`, `.opacity-100` (5% steps matching PERCENT_STEPS from 0 to 100)
- border: `.border-s`, `.border-m`, `.border-bottom-s`, `.border-top-s`
- shadow: `.shadow-s`, `.shadow-m`, `.shadow-l`
- cursor and effects: `.pointer`, `.hover:bg-accent`, `.hover:text-accent`, `.shadow-hover-s`
- responsive prefixes: `sm:` (min 480px), `md:` (min 768px), `lg:` (min 1024px), `xl:` (min 1280px), `xxl:` (min 1536px), `ultra:` (min 1920px)

```html
<!-- card layout example -->
<div class="flex-column g-1 p-2 bdr-1 border-s bg-container shadow-s md:flex-row">
  <div class="flex-1">
    <h3 class="fs-12 bold">system overview</h3>
    <p class="fs-09">live server telemetry</p>
  </div>
  <button class="pointer bdr-05 p-05 bg-accent text-white hover:bg-accent-d">view</button>
</div>
```

### dynamic classes and safelisting

when optimize css is on, utility classes are tree shaken and obfuscated. to prevent dynamic or runtime classes from being removed:

- template literals: prefixes like ``btn-${size}`` are automatically detected and preserved unobfuscated.
- application config: specify `safelist` in `config/app.js` under `css.safelist: ['card', 'badge-*', /^nav-/]`. exact tokens preserve that specific class and its responsive variants (such as `md:card`). wildcard tokens ending in `*` preserve all matching prefixed utilities and their responsive variants (such as `md:btn-large`).

## global frontend dom utilities

available globally in client side scripts:

- `select(selector, parent)`: `querySelector` shorthand
- `selectAll(selector, parent)`: `querySelectorAll` returning true array
- `listen(element, event, handler)`: adds event listener, returns cleanup function
- `addClass(classes, element)` / `removeClass(classes, element)` / `toggleClass(classes, element, state?)` / `hasClass(classes, element)` (`classes` is a single class, a space-separated string, or an array of class names; toggle applies to every class and `hasClass` requires every class, returns false if element is null or missing)
- `notify(message, timerMs)`: toast notification that auto dismisses after `timerMs` milliseconds; always pass an explicit timer such as `notify('saved', 3000)`, because a bare `notify(message)` with no timer never auto dismisses
- `modal(htmlString, callback)`: display interactive modal dialog
- `Socket`: browser websocket client (`connect`/`emit`/`on`/`off`), documented in the browser socket client section below
- `createFragment(html)`: parses html into a cached template fragment
- `appendMany(container, ...nodes)`: appends multiple nodes, fragments, or html strings in a single dom operation
- `escapeHtml(val)`: escapes html special characters
- `escapeJs(val)`: escapes javascript string and template literal special characters
- `sleep(ms)`: promise delay
- `nextFrame()`: promise resolving after animation frames

because `dstrn.js` guarantees these globals alongside `Socket` and `dSPA`, never write paranoid existence checks like `if (typeof fetch === 'undefined')` or `if (window.Socket && typeof window.Socket.on === 'function')`, and never wrap entire scripts in an IIFE (`(() => {})()`), which adds nothing and results in worse code.

## browser socket client

`Socket` in browser scripts is the client websocket, a different surface from the server side `Socket` route registration facade. the framework connects it on page boot and reconnects it automatically after a close; `connect(url = '/ws')` returns a promise that resolves when the socket opens and rejects when the socket errors before opening, so attach a `catch` or await it (calling it while connecting returns the same in flight promise, and while open returns an already resolved promise), and `emit(event, data = {}, target = null)` while not connected queues the event (keeping only the latest data per event and target) and triggers a connection, flushing queued events on open:

- `Socket.emit(event, data, target)`: sends `{ event, data }` to the server socket handler for `event`, plus `target` when one is given; the handler reads the payload as `req.body`
- `Socket.on(event, callback)`: registers a client callback for incoming messages and returns an unsubscribe function; in `dSPA` scoped page scripts the registration is also removed automatically with the script scope on navigation, while registrations made outside scoped page scripts (including in component code) must be removed manually with the returned function or `Socket.off`
- `Socket.off(event, callback)`: removes `callback` for `event`, or every callback for `event` when the callback is omitted

payload shapes differ by how the message was sent, so write callbacks for the shape of the event they handle:

- normal server event sends (`Socket.broadcast(event, data)`, `Socket.toUser(...)`, `Socket.toSession(...)`, and the other targeted event sends) reach callbacks registered with `Socket.on(event, ...)` as the data payload only; the wire message is `{ event, data }` and the callback receives `data`
- `d-wire` handler responses: when a server socket handler registered for an event returns `json(...)`, the wire message is a `d-wire:json` envelope `{ event: 'd-wire:json', handlerEvent: '<handler event>', code, data }` and callbacks registered with `Socket.on('<handler event>', ...)` receive that full envelope, so the payload is `envelope.data`, not the callback argument itself
- when a server socket handler returns `render(...)`, the `d-wire:render` message is consumed by the framework to morph the handler target and is not delivered to `Socket.on('<handler event>', ...)` callbacks; use `d-wire` targets for rendered updates and reserve client callbacks for broadcast and `json(...)` handler responses

```javascript
Socket.connect().catch(() => {
  notify('realtime connection failed, retrying', 3000);
});

const onMessage = (message) => {
  const item = document.createElement('div');
  item.textContent = message.content;
  select('#chat-messages').append(item);
};
Socket.on('chat:new', onMessage);

const offCounter = Socket.on('counter:increment', (envelope) => {
  notify(`count ${envelope.data.count}`, 3000);
});

Socket.emit('chat:message', { content: 'hello' });

// cleanup runs later, when this registration is no longer needed, never
// synchronously after emit: Socket.off('chat:new', onMessage); offCounter();
```

## dspa router summary

see [spa-router.md](./spa-router.md) for full documentation:

- standard `<a>` tags are only intercepted when marked with `d-link` attribute (`<a href="/url" d-link>`)
- segment `d-link` strictly along layout boundaries (`d-link` only within the same layout, plain `<a>` across layouts with different `<head>` assets, computed from active route group in shared partials)
- `<d-link href="/url">` is always intercepted and supports `target`, `src`, `mode`, and `preserve-scroll`
- `<d-form action="/url" method="POST">` submits via fetch and auto injects CSRF headers
- all scripts inside swapped content re-execute automatically on navigation in an auto cleanup scope; use `d-spa-ignore` to skip and `d-spa-keep` to preserve elements/scripts across body swaps; persistent SPA scripts use `<script type="text/dspa">`

## real time reactivity (d-wire and d-live)

dframework provides two distinct reactivity systems:

### d-wire (user action to server event)

use `d-wire` when user interaction triggers a server action:

```html
<!-- frontend template -->
<button d-wire="counter:increment" d-target="#counter-box">+1</button>
<div id="counter-box">{{ count }}</div>
```

```javascript
// backend handler in routes/wire.js
import Counter from '../models/Counter.js';

Socket.on('counter:increment', async (req) => {
  const counter = await Counter.firstOrCreate({}, { count: 0 });
  await counter.increment('count');
  return render('partials.counter', { count: counter.count });
}).targets(['#counter-box']);
```

note: the rendered count is the loaded instance snapshot value; concurrent handlers that loaded the same value render the same incremented number while the database column, updated with atomic relative sql, ends higher. this example assumes a single row counters table, because `firstOrCreate` with empty attributes takes the first row (no ordering) when any row exists.

### d-live (database change stream)

use `d-live` to automatically refresh a DOM region whenever a database table changes. no backend handler needed:

```html
<!-- updates automatically when records in 'posts' table are created or updated -->
<div d-live="posts" d-live-filter="status:published">
  @foreach (posts as post)
    <article>{{ post.title }}</article>
  @endforeach
</div>
```

## authoring custom web components (dComponent)

all custom components extend `dComponent`:

```javascript
// public/js/components/UserBadge.js
class UserBadge extends dComponent {
  static tag = 'd-user-badge';
  static props = {
    userId: { type: 'number', default: 0 }
  };

  template() {
    return `<span class="badge">loading</span>`;
  }

  mount() {
    this.effect(async () => {
      const user = await fetch(`/api/users/${this.state.userId}`).then(r => r.json());
      this.setState({ user });
    });
  }

  render() {
    const el = this.querySelector('.badge');
    if (this.state.user && el) {
      el.textContent = this.state.user.name;
    }
  }
}

dComponent.define(UserBadge);
```

### performance characteristics

- **batched mount & cached template stamping:** initial `mount()` is batched via `requestAnimationFrame` to ensure child nodes are parsed in light DOM before initialization. `template()` strings are preparsed once on `define()` and stamped via cached `cloneNode(true)`.
- **static fragment caching & safe dom insertion:** `dComponent.fragment(html)` caches parsed templates in an LRU map. `dComponent.appendMany(target, ...nodes)` mounts multiple nodes in a single batched DOM insertion. `this.setChildren(content)` replaces component child nodes safely using cached template fragments.
- **3-phase microtask update queue:** state and prop mutations coalesce into an ordered 3-phase microtask flush: attribute sync, surgical render, effects and form sync.

### lifecycle hooks

| method | timing | description |
| :--- | :--- | :--- |
| `template()` | before mount | returns initial html string to populate inner dom |
| `mount()` | on first connection | initializes component logic and registers effects |
| `connected()` | on every connection | called whenever element is attached to document |
| `render()` | on state/prop change | performs surgical dom updates |
| `onPropChanged(name, old, new)` | on prop mutation | reacts to specific property changes |
| `onLocaleChanged(locale)` | on locale change | reacts to element or global locale updates |
| `syncForm()` | form/manual | synchronizes ElementInternals form value; can be overridden for custom form submission rules |
| `onscreen()` | on viewport entry | called when component enters viewport via intersection observer |
| `offscreen()` | on viewport exit | called when component leaves viewport via intersection observer |
| `destroy()` | on disconnection | teardown hook called when element is removed from dom |

### helper methods and reflection

- `this.listen(target, type, handler, opts)` / `this.listenAll(targets, type, handler, opts)`: register DOM listeners through the component so they are tracked; `listen` returns an off function, `listenAll` returns one combined off function, and `this.unlisten(target, type, handler)` / `this.unlistenAll(targets, type, handler)` remove registrations by target, type, and handler. listeners registered while `render()` runs are removed before the next render, and all other tracked listeners are removed during disconnect cleanup
- `this.setTimeout(fn, ms)` / `this.setInterval(fn, ms)` / `this.requestAnimationFrame(fn)`: register timers through the component so they are tracked and return ids for `this.clearTimeout(id)` / `this.clearInterval(id)` / `this.cancelAnimationFrame(id)`; every tracked timer and animation frame is cleared automatically during disconnect cleanup
- `this.on(event, callback)` / `this.off(event, callback)` / `this.emit(event, ...args)`: component local event surface; `on` returns an unsubscribe function, `emit` calls the local listeners with the given arguments and also dispatches a bubbling, composed `CustomEvent` whose `detail` is the single argument, or an array of the arguments when several are given. local listeners are cleared during disconnect cleanup
- `this.setState(partialOrUpdater, needsRender = true)`: merges an object onto `this.state` or calls `updater(this.state)` when given a function, then schedules a render; pass `false` as the second argument to apply the changes without scheduling a render. direct `this.state` mutation outside `render()` schedules a render the same way, while mutating state inside `render()` is dropped, so compute new state in handlers and effects, never in `render()`
- never register timers, animation frames, DOM listeners, or `Socket.on` subscriptions inside a component through globals (`window.addEventListener`, global `setTimeout`/`setInterval`/`requestAnimationFrame`, or a `Socket.on` whose returned off function is discarded): `dComponent` cannot see or clear those registrations, so they leak across disconnects, `dSPA` swaps, and reconnects and then fire again on the next mount. use the tracked `this.*` methods above, keep the function returned by `Socket.on` and call it from `destroy()` for socket subscriptions, and treat the tracked methods as the required authoring surface for custom components
- `this.t(key, params, fallback)`: resolves localized translation strings with automatic tag scoped lookup, parameter interpolation, and hierarchical locale detection.
- `dComponent.setLocale(locale)`: sets the active client locale and reactively updates all mounted component instances.
- `dComponent.getLocale()`: returns the current client locale code.
- `dComponent.setTranslations(locale, dict)`: registers new language dictionaries or overrides existing component translations.
- `dComponent.t(key, params, fallback, locale)`: static translation helper to translate strings outside component instances.
- `this.reflectAttribute(name, value)`: immediately reflects a property or attribute value to the host DOM element safely without triggering recursive `attributeChangedCallback` execution.
- `this.isProgrammaticUpdate`: read-only boolean getter indicating if property mutations are currently occurring via property setters and `onPropChanged()`.
- `this.syncForm()`: triggers form value synchronization with parent form `ElementInternals`.

### overriding built in components

user components in `public/js/components/` can override any built in UI component (such as `dCheckbox.js`). `dComponent` itself is immutable and cannot be overwritten by user code.

## zero build automatic asset compilation

the framework compiles `storage/framework/public/js/dstrn.js` and `storage/framework/public/css/dstrn.css` automatically on startup when running `dstrn serve` (served at `/js/dstrn.js` and `/css/dstrn.css`).

- never edit compiled `dstrn.js` or `dstrn.css` directly; changes will be overwritten on next server start
- there are no manual frontend build or compile commands (e.g. `npm run build`); the compiler runs on boot, and `dstrn build` is native packaging only, never a frontend build step
- if a rebuild is needed, ask the user to restart their development server
- author modular components in `public/js/components/<ComponentName>.js`
- author custom styles in `public/css/app.css` or other files