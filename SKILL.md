---
name: dframework
description: >-
  comprehensive guide and rules for writing dframework applications, controllers, routing, views, models, migrations, reactivity, frontend, jobs, and native plugins. Use whenever developing, reviewing, refactoring, or generating code in dframework projects.
---
# dframework guidelines

core engineering principles and architectural standards for dframework projects.

## core mandate

dframework is not a traditional express or node framework. it uses a laravel inspired architecture with global facades, active record models, compiled views, and return based response helpers.

every agent working on dframework projects must follow these fundamental rules:

1. never rely on `SKILL.md` alone or stop reading after its opening lines; always read the relevant guides in `references/` before writing or refactoring any feature so you do not miss critical architectural rules, edge cases, or contracts
2. never use `res.json()`, `res.send()`, `res.status()`, or `res.redirect()`; controllers must return global response helpers (`return json()`, `return render()`, `return redirect()`, `return back()`, `return abort()`, `return status()`, `return stream()`)
3. never import global facades or response helpers (`Route`, `Socket`, `DB`, `Auth`, `Session`, `Job`, `Log`, `Config`, `Storage`, `Tracker`, `Mail`, `render`, `json`, `redirect`, `back`, `abort`, `status`, `stream`, `validate`, `sanitizeBody`, `t`, `ruby`, `escapeHtml`, `escapeJs`); they are attached to the global scope on startup
4. only import specific framework components when required (`Model`, `Paginator`, `RateLimiter`, `Hash`, `Locale`, `Inflector`, `Env`, `SqlHelpers` from `'dframework'`)
5. always prioritize active record `Model` subclasses (`User.find(id)`, `User.with('profile').where('status', 'active').get()`, `static casts = { metadata: 'json' }`, `static fillable = ['name', 'email']`) over raw `DB.table()` or `DB.query()` for entity data access, relationships, and mutations; define `static fillable` or `static guarded` on models to protect against mass assignment vulnerabilities; all database queries must use parameterized bindings (`?` placeholders) and never interpolate raw variables into sql strings
6. wrap multi step writes, dependent inserts, updates, deletes, and rollback sensitive mutations in `DB.transaction(async () => {})` as soon as the pattern emerges so database state is never left incomplete
7. when consuming model relationships, always use standard async method calls (`await model.relation()`), concurrent resolvers (`await Promise.all([this.album(), this.genre()])`), or direct property access (`model.relation`); preloaded relations via `.with()` or `.load()` are cached in memory and resolve in zero database queries; internal framework state is private and encapsulated and must never be accessed directly
8. organize reusable business and domain logic in `services/` (your primary asset for logic shared by controllers and jobs), pure transformations, parsers, lexers, formatters, and view model builders in `lib/`, static text templates in non code files in `lib/` or `public/`, and structured domain presets or catalogs in `config/*.js` read via `Config.get()` so controllers stay thin coordinators
9. standardize cross cutting view data into one normalized view model contract for shared `<head>` and chrome partials using route group middleware (`return next({ chrome })`), `services/`, and shared `lib/` builders rather than branching on controller payload shapes or duplicating query checks
10. order routes strictly by segment specificity (static paths, single segment params, multi segment params); because `:param` captures an entire segment, handle format or extension variants inside controller actions instead of suffix routes
11. verify frontend utility classes exist in `dstrn.css` before using them; never assume tailwind or bootstrap classes exist
12. use `select()`, `selectAll()`, or `querySelector` and `querySelectorAll` for DOM manipulation
13. always prioritize and use built in frontend components (`d-breadcrumb`, `d-buttongroup`, `d-calendar`, `d-datepicker`, `d-checkbox`, `d-codeblock`, `d-color-picker`, `d-combobox`, `d-context-menu`, `d-drawer`, `d-dropdown`, `d-file-input`, `d-hamburger`, `d-hold-button`, `d-icon-button`, `d-image-input`, `d-key`, `d-loader`, `d-menubar`, `d-modal`, `d-morph`, `d-navmenu`, `d-notification`, `d-otp`, `d-popover`, `d-progress`, `d-questionnaire`, `d-radiobutton`, `d-sidebar`, `d-skeleton`, `d-slider`, `d-text-input`, `d-toggle`, `d-tooltip`, `d-virtual-list`); for responsive mobile navigation menus, always use `<d-hamburger target="#nav-links" breakpoint="md">` instead of writing custom JavaScript menu toggles
14. never manually include `<link href="/css/dstrn.css">` or `<script src="/js/dstrn.js">` in `<head>`; the framework automatically injects them, and manual inclusion will crash runtime JavaScript
15. adhere to the 3-tier surface elevation system (`bg-container-d`, `bg-container`, `bg-container-l`), text contrast hierarchy (`text-content`, `text-content-l`), and micro-gap spacing; place localized frontend compute in view `@js` blocks near usage
16. keep `.d` views, `public/css/`, and `public/js/` cleanly separated: `@js` blocks are authorized for view arrays and presentation mapping, and small `<script>` blocks in `.d` are valid when `dSPA` should rerun them on navigation, while large scripts belong in `public/js/<page>.js` fed via `@json(data)` or `data-*` attributes (or `.d-none` panels in `.d` instead of parsing HTML strings in JS), and page styles belong in `public/css/` instead of `<style>` blocks or inline SVG data strings
17. use `@include('partial.name')` for pure UI components without passing data arguments; partials inherit parent view scope automatically. Reserve `dComponent` custom elements for canvas rendering, audio/timer loops, or heavy client javascript. For dynamic list and component mounting, leverage `dComponent.fragment()` and `dComponent.appendMany()` (or `createFragment()` and `appendMany()` from utils) to benefit from template caching and single operation DOM batching
18. always use the `Locale` facade (`import { Locale } from 'dframework'`; `Locale.set('ja')`) to switch or persist user locale; never set `locale` cookies or parse headers manually
19. resolve static i18n keys literally at the controller, service, or `.d` view boundary; never place `@t('key')` inside `public/js/*.js` or store dynamic key names in `config/` arrays, and pass resolved strings to client scripts via DOM attributes or a layout level `@json(data)` partial
20. always ask the user whether Japanese text should use `@ruby` directives and furigana bracket annotations (`漢字[かんじ]`) or plain Japanese text
21. always ask the user whether the application/implementation should use the runtime SPA or classic web navigation
22. to check missing translations and ensure key parity across locales, use the `dstrn lang:lint` command
23. middleware references must use explicit `ClassName@method` string syntax (e.g. `'AuthMiddleware@requireAuth'`) or instantiated objects (`RateLimiter`); short alias strings like `'auth'` do not exist; middleware can pass downstream data to controllers and views using `return next({ key: value })` or `return next().with({ key: value })` (built in request properties, including `app` and `res`, are read only and throw if passed through `next()`)
24. segment `d-link` strictly along layout boundaries: `dSPA` swaps targets without reloading `<head>` stylesheets or layout scripts, so use `<d-link>` or `<a d-link>` only within the same layout, plain `<a>` across layouts, and compute `d-link` from the active route group in shared navigation partials; use `<d-form>` for AJAX form submission
25. never use native browser `alert()` or `confirm()`; use `notify()`, `modal()`, or `d-modal` instead
26. keep controllers small and focused; delegate heavy background tasks to `Job.dispatch()` and scheduled tasks to `console/Schedule.js`; jobs are isolated worker units that must never import or dispatch other jobs (share logic via `services/` or `lib/`), and can broadcast real time websocket events or target specific users via `Socket.broadcast()`, `Socket.toUser()`, and `Socket.setState()`
27. never write custom scripts to manually compile views or alter view compiler logic; views are compiled 100% automatically by the framework runtime
28. never edit `dstrn.js` or `dstrn.css` directly; these bundles are regenerated automatically on server start and whenever changes in `public/css/components/` or `public/js/components/` are detected, and direct edits will be wiped
29. never search for or execute frontend build, rebuild, or compile commands (e.g. `npm run build` or `dstrn build`); the asset compiler runs automatically when starting `dstrn serve`
30. never edit framework source code (`dframework/core/` or `node_modules/dframework/`) to fix project related issues; work entirely within user project files, and rely on the SKILL and documentation rather than inspecting internal implementations
31. never run dframework internal source code tests (`npm test` in `dframework/`) for user projects; internal tests are completely unrelated to user applications
32. never write custom one off test scripts to query the database or inspect models; always use `dstrn tinker` (e.g. `dstrn tinker "await Model.method()"` or `dstrn tinker --execute="await Model.count()"`) to inspect models, test queries, and debug state since all models and facades are fully loaded
33. all comments must strictly be explaining why rather than what
34. prioritize clean, expressive code rather than heavily relying on comments
35. avoid excessive type checks and paranoid environment guards like `if (typeof fetch === 'undefined')` or `if (window.Socket && typeof window.Socket.on === 'function')`; browser APIs (`fetch`) and framework globals (`Socket`, `dSPA`, `select`, `listen`) are guaranteed to exist
36. never wrap entire scripts inside an IIFE (`(() => {})()`); `dSPA` already isolates swapped scripts in an auto cleanup scope, and top level IIFE wrappers add pointless nesting and worse code
37. elements with `btn` and `btn-` classes do not need additional padding, border radius, or flex settings; inline flex alignment, centered content, padding, and border radius are built into `.btn`. there are no button size classes (like `btn-sm`); when necessary, apply `fs-` font size classes (e.g. `fs-08`, `fs-09`) to scale buttons and components proportionally because all dimensions use em units
38. model instances hold their state privately; never clone them with `structuredClone` or object spread (both silently lose attribute values), instead serialize with `toJSON()` or read individual attributes
39. application properties (`db`, `queue`, `router`, `socketRouter`, `views`, `errorHandler`, `sessionStore`, `mail`, `tracker`, `models`, `logger`) are read only after construction; configure the logger through the application options instead of replacing `app.logger` afterwards

## check the detailed references related to the implementation before proceeding

do not treat `SKILL.md` as sufficient on its own. before writing or modifying code for any subsystem below, open and read the matching reference guide in full so every rule, signature, and architectural boundary is respected:

- [frontend design system](./references/frontend-design-system.md): 3-tier surface elevation, typographic hierarchy, micro-gaps, app shell layout, and view compute separation
- [dspa client router](./references/spa-router.md): anchor interception, `<d-link>`, `<d-form>`, transition hooks, swap targets, and scoped script lifecycle
- [built in frontend components](./references/frontend-components.md): complete catalog of integrated UI elements (inputs, dropzones, modals, drawers, comboboxes, hold buttons, morphing)
- [localization and i18n](./references/localization-and-i18n.md): Locale facade, t() helper, @t directive, furigana ruby support, dstrn lang:lint, and dictionary structure
- [globals, facades, and helpers](./references/globals-facades-helpers.md): complete inventory of global helpers, facades, type checks, and explicit imports
- [controllers, routing, and responses](./references/controllers-routing-responses.md): controller class conventions, route definitions, group modifiers, validation, and response helpers
- [models, database, and migrations](./references/models-database-migrations.md): active record model methods, relationships, fluent query builder, raw queries, migrations, and storage disk file management
- [views and templating](./references/views-templates.md): `.d` template directives, loops ($index, $first, $last), conditionals, layouts, slots, server javascript blocks, and automatic CSRF
- [frontend, dspa, and reactivity](./references/frontend-spa-reactivity.md): `dstrn.css` utility classes, dSPA router, `d-wire`, `d-live`, and `dComponent` custom elements
- [jobs, scheduler, and websockets](./references/jobs-scheduler-websockets.md): worker thread jobs, task scheduler commands, frequencies, and websocket routes
- [native bridge and plugins](./references/native-plugins-bridge.md): `dNative` APIs, zero config 4-file plugins, and platform simulation tools
- [testing and quality assurance](./references/testing.md): test runner (dstrn test), test scaffolding (dstrn make:test), unified test facade (Tester), browser simulation (browse), and database assertions
- [cli commands and tools](./references/cli-commands.md): built in commands for lifecycle, migrations, database, generators, system, and native platforms
- [architecture and anti patterns](./references/architecture-and-anti-patterns.md): project directory layout, architectural boundaries, and common mistakes table

## execution checklist

before finalizing code in any dframework application:

- [ ] verify relevant guides in `references/` were read before implementing or refactoring features
- [ ] verify all controller and middleware handlers use `return` with response helpers (no `res.json()` or `res.send()`)
- [ ] verify controllers stay thin coordinators using `services/` for shared business logic, `lib/` for pure builders/parsers/static text templates, and `config/*.js` via `Config.get()` for domain presets
- [ ] verify multi step database writes and rollback sensitive mutations use `DB.transaction(async () => {})`
- [ ] verify route groups and shared partials use one normalized view model contract without duplicating query checks or controller imports
- [ ] verify routes are ordered by segment specificity (static, single segment param, multi segment param) with format variants handled in controller actions
- [ ] verify jobs do not import or dispatch other jobs and delegate shared logic to `services/` or `lib/`
- [ ] verify no global facades (`DB`, `Route`, `Socket`, `Auth`, `Log`, `Config`, `Job`, `Session`, `Storage`, `Tracker`, `Mail`) were unnecessarily imported
- [ ] verify middleware references use 'ClassName\@method' (e.g. 'AuthMiddleware\@requireAuth') and never short aliases like 'auth'
- [ ] verify no manual `<link href="/css/dstrn.css">` or `<script src="/js/dstrn.js">` tags were added in `<head>`
- [ ] verify `js/dstrn.js` and `css/dstrn.css` were not edited directly
- [ ] verify no unnecessary frontend build scripts or commands were executed
- [ ] verify framework core source code was not modified to solve application issues
- [ ] verify dframework internal tests were not run on user project tasks
- [ ] verify translations were checked for missing keys using dstrn lang:lint
- [ ] verify static i18n keys (`@t('key')`, `t('key')`) live strictly at the controller, service, or `.d` boundary (never in `public/js/*.js` or dynamic `config/` arrays)
- [ ] verify no custom view compilation scripts were created or core view rendering logic modified
- [ ] verify user was asked whether Japanese text requires @ruby furigana annotations or plain text
- [ ] verify locale switching uses Locale.set() and never manual cookie writing
- [ ] verify UI adheres to 3-tier surface elevation (bg-container-d, bg-container, bg-container-l) and text hierarchy
- [ ] verify `.d` templates keep `@js` compute and small `dSPA` rerun `<script>` hooks only when needed, while page CSS lives in `public/css/` and large JS lives in `public/js/<page>.js` without `<style>` blocks or inline SVG data strings
- [ ] verify localized frontend compute is placed in view @js blocks and pure UI components use @include partials without data arguments
- [ ] verify SPA links use `<d-link>` or `<a d-link>` strictly within the same layout boundary (plain `<a>` across layouts, computed in shared nav partials) and forms use `<d-form>`
- [ ] verify entity data operations, relationships, and attribute casting (static casts) prioritize active record Model subclasses over raw DB calls
- [ ] verify models declare static fillable or static guarded to safeguard mass assignment on create() and update()
- [ ] verify production migrations and seeders execute non-interactively via --force flag in deployment scripts
- [ ] verify relationships are eager loaded with with() or load() and consumed via standard async methods (await model.relation()), concurrent resolvers (await Promise.all([this.album(), this.genre()])), or property access without touching private internal state
- [ ] verify file operations and uploads use Storage.disk() rather than manual filesystem writes
- [ ] verify all database queries use parameterized `?` bindings
- [ ] verify utility CSS classes match `dstrn.css` conventions and not tailwind
- [ ] verify built in UI elements (d-text-input, d-combobox, d-modal, d-image-input, etc.) are used for widgets
- [ ] verify responsive mobile navigation uses <d-hamburger> with target and breakpoint rather than custom JavaScript menu toggles
- [ ] verify model and database inspection uses dstrn tinker with inline code rather than scratch test scripts
- [ ] verify no emojis, use the framework's <i class="dstrn-*"> icon font instead
- [ ] verify comments clearly explain why
- [ ] verify functions adhere to maximum nesting depth of 3 levels
- [ ] verify scripts have no paranoid existence checks (`typeof fetch === 'undefined'`, `window.Socket && typeof window.Socket.on === 'function'`) and no top level IIFE wrappers
- [ ] verify controller and middleware methods are marked async only when using await or performing asynchronous operations
- [ ] verify elements with btn and btn- classes do not carry redundant padding, border radius, or flex utility classes