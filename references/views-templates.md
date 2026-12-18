# views and templating

dframework uses a compiled server side template engine with `.d` file extension, located in the `views/` directory. templates compile to efficient javascript functions.

## referencing views

view paths use dot notation matching the directory tree under `views/`:

- `views/home.d` is referenced as `'home'`
- `views/app/users/index.d` is referenced as `'app.users.index'`
- `views/layouts/app.d` is referenced as `'layouts.app'`

## zero config automatic compilation

view compilation is handled 100% automatically by the framework runtime (`ViewEngine`). templates are compiled in memory on first access and hot reloaded automatically in local development.

never write custom view compilation scripts, run manual compiler tools, or modify core framework rendering logic. there is zero build step or manual compilation script needed for views.

## directive reference

| directive | description |
| :-------- | :---------- |
| `@extends('layout')` | extends a parent layout template |
| `@section('name') ... @endsection` | defines a section of content for a layout placeholder |
| `@yield('name')` | renders a named section placeholder in a layout |
| `@include('partial')` | renders a partial view inheriting parent variables |
| `@if (expr) ... @elseif (expr) ... @else ... @endif` | conditional rendering |
| `@foreach (arr as item) ... @endforeach` | array iteration |
| `@forelse (arr as item) ... @empty ... @endforelse` | array iteration with empty fallback |
| `@for (init; cond; step) ... @endfor` | loop iteration |
| `@pagination(paginator, spa, target)` / `@endpagination` | renders pagination navigation controls (standalone or custom markup block) |
| `@js ... @endjs` | executes localized presentation compute in template |
| `@json(variable)` | serializes server data to json for script tags; inside an attribute value only in a single quoted attribute (see output contexts below) |
| `@t('key', params)` | renders translated string |
| `@ruby('text', 'rt')` | renders pronunciation ruby tags |

## basic output and escaping

- `{{ expression }}`: context-aware escaped output; the compiler detects the context the value lands in and applies the matching encoding automatically (see output contexts below), so plain `{{ }}` needs no helpers and produces no compile errors or warnings in any context, and safe values render unchanged. its encoding safety comes from that context-aware compilation, not from html escaping alone, which by itself would not cover unquoted attributes, inline handlers, or javascript syntax. url attributes are the exception for schemes, as detailed below
- `{!! rawHtml !!}`: unescaped raw html output
- `@json(variable)`: serializes variable to json in javascript context

### output contexts

`{{ }}` needs no context helpers and produces no compile errors or warnings for where it is used: the compiler detects the output context and encodes for it automatically, so existing templates work unchanged and safe values render unchanged, with the url scheme exception in the first bullet below. `safeUrl()`, `attr()`, and `escapeJs()` remain available as optional explicit helpers for cases where a developer wants the behavior spelled out in the template:

- url attributes (`href`, `src`, and similar): quoted url attributes are html-escaped like other quoted attributes, and unquoted url attributes get the same automatic `attr()` breakout encoding as other unquoted attributes; neither is scheme-neutralized automatically, so a plain `<a href="{{ url }}">link</a>` with an untrusted or user-supplied url keeps a `javascript:` or `data:text/html` scheme intact; validate such urls before interpolating them, or use the optional explicit helper `<a href="{{ safeUrl(url) }}">link</a>`, which maps unsafe schemes to `#`. `data:` image urls and mid-url segments are unaffected by the compiler
- unquoted attribute values: the compiler encodes breakout characters such as spaces and equals signs automatically, so a spaced value stays inside the attribute instead of breaking out into a new attribute; quoting the attribute remains the normal form, and the optional explicit form is `attr()` emitted through raw output syntax as in `<div id={!! attr(value) !!}>x</div>`, because `attr()` output is already escaped and additionally encodes those characters
- inline event handlers (`onclick` and similar): the compiler applies handler-safe encoding automatically, so escaped quotes cannot be reintroduced into the handler code when the html parser decodes entities in the attribute value
- javascript expressions in `<script>`: the compiler applies javascript-safe encoding automatically to expressions and template literals, covering syntax such as quotes, backslashes, backticks, `${...}` substitutions, and `</script>` sequences that html escaping alone would pass through; pass structured data with `@json(data)` in a script tag (`const data = @json(data);`), and the optional explicit form for a single string value inside a quoted javascript string is raw output with `escapeJs()`, as in `<script>const val = "{!! escapeJs(value) !!}";</script>`
- `@json()` inside an attribute value: only the single quoted form works, as in `<div data-props='@json(data)'>x</div>`; `@json` escapes `<`, `>`, `&`, single quotes, and double quotes inside string values, but structural double quotes of the json itself remain, so a double quoted attribute such as `data-props="@json(data)"` is terminated early by the json and lets spaced values inject new attributes

```html
<!-- escaped -->
<div class="user-name">{{ user.name }}</div>

<!-- unescaped raw html -->
<div class="content">{!! post.renderedBody !!}</div>

<!-- embedded in javascript -->
<script>
  const initialData = @json(user);
</script>
```

## control structures

```html
<!-- conditionals -->
@if (user && user.isAdmin)
  <span class="badge">admin</span>
@elseif (user)
  <span class="badge">member</span>
@else
  <a href="/login" class="link">login</a>
@endif

<!-- loops ($index, $first, and $last are automatically available) -->
@foreach (posts as post)
  <article class="flex-column g-1">
    <h3>{{ post.title }}</h3>
    <p>{{ post.excerpt }}</p>
    @if ($last)
      <span>end of feed</span>
    @endif
  </article>
@endforeach

<!-- loops with empty state fallback ($index, $first, and $last are available) -->
@forelse (notifications as note)
  <div class="notification-item">{{ note.text }}</div>
@empty
  <div class="empty-state">no notifications found</div>
@endforelse

<!-- standard for loop -->
@for (let i = 0; i < count; i++)
  <span class="dot"></span>
@endfor
```

## layouts and sections

layouts establish reusable page wrappers with `@yield` placeholders. child views extend layouts with `@extends` and supply content with `@section`.

```html
<!-- views/layouts/app.d -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{{ title || 'dframework app' }}</title>
</head>
<body class="flex-column min-h-100svh">
  @include('partials.nav')

  <main class="flex-1 p-2">
    @yield('content')
  </main>

  @include('partials.footer')
</body>
</html>
```

```html
<!-- views/app/users/index.d -->
@extends('layouts.app')

@section('content')
  <div class="flex-column g-2">
    <h1>users</h1>
    @foreach (users as user)
      <div class="user-row">{{ user.name }} ({{ user.email }})</div>
    @endforeach

    @pagination(users)
  </div>
@endsection
```

## pagination

the view engine integrates with the framework `Paginator` class returned by model `.paginate()` methods. paginators are directly iterable in loops and support automatic or custom markup:

```html
<!-- automatic controls with standard navigation (standalone directive) -->
@pagination(users)

<!-- or direct unescaped links output -->
{!! users.links() !!}

<!-- opt-in dspa navigation -->
@pagination(users, true)

<!-- dspa targeting specific container -->
@pagination(users, true, '#users-container')

<!-- custom html with block scoped variables (prev, next, current, last, total, perPage, paginator); prev/next are framework-generated urls, and safeUrl() below is the optional explicit form (plain {{ prev }} / {{ next }} would render them html-escaped only, without scheme neutralization) -->
@pagination(users)
  <div class="custom-pagination">
    <span>page {{ current }} of {{ last }} ({{ total }} records)</span>
    @if (prev)
      <a href="{{ safeUrl(prev) }}" class="btn">previous</a>
    @endif
    @if (next)
      <a href="{{ safeUrl(next) }}" class="btn">next</a>
    @endif
  </div>
@endpagination
```

## includes and pure ui partials

use `@include('partial.name')` for pure ui and rendering components (cards, list rows, headers, navigation widgets). `@include` takes only the template name and automatically inherits all variables from the parent view scope. do not pass data objects as a second argument:

```html
@include('partials.header')
@include('app.components.card')
```

- if a widget requires heavy client javascript, canvas rendering, audio loops, or carousels, author a custom `dComponent` instead

## server side javascript compute blocks

heavy lifting (data loading, domain calculations, DB queries) belongs in controllers. 100% of design and frontend rendering compute belongs in localized `@js` blocks in the template:

```html
@js
  // format data and compute presentation tiers near usage point
  const isOptimal = ping < 50;
  const statusColor = isOptimal ? 'text-green' : 'text-red';
  const statusBg = isOptimal ? 'background: rgba(21, 128, 61, 0.2)' : 'background: rgba(220, 38, 38, 0.2)';
  const formattedDate = new Date(timestamp).toLocaleDateString('en-GB', { day: '2-digit', month: 'short' });
@endjs

<div class="flex-row align-center g-1 p-1 bdr {{ statusColor }}" style="{{ statusBg }}">
  <span>{{ ping }}ms</span>
  <span class="fs-08 text-content">{{ formattedDate }}</span>
</div>
```

- keep `@js` blocks near where variables are consumed
- avoid redundant recalculations across template loops

## separating markup, styles, and scripts

keep `.d` views, `public/css/`, and `public/js/` cleanly separated:

- keep `.d` templates focused on layout structure, `@foreach` rendering over small `@js` view arrays, and authorized `@js` presentation compute blocks
- avoid inline `<style>` blocks and inline SVG data strings inside `.d` templates; place page specific styles in `public/css/` and static image assets in `public/`
- small inline `<script>` tags inside `.d` pages are valid when `dSPA` is expected to rerun them on navigation (making per view scoped hooks obvious), while large page scripts belong in `public/js/<page>.js`
- pass server state to `public/js/<page>.js` via a script tag `const data = @json(data)` or a single quoted `data-config='@json(data)'` attribute (never a double quoted attribute, since `@json` is not context-aware for attributes) rather than embedding logic inside views; plain `{{ }}` output needs no such care for its encoding contexts, because the compiler encodes each value automatically for the context it lands in, except that url attribute values are not scheme-neutralized automatically (quoted ones are html-escaped like other quoted attributes and unquoted ones get automatic `attr()` breakout encoding like other unquoted attributes), so validate untrusted urls or use the optional `safeUrl()` helper there
- render switchable panels directly in `.d` with `.d-none` and toggle classes in JS instead of building or parsing HTML strings in client scripts

```html
<!-- views/reports/show.d -->
@extends('layouts.app')

@section('content')
  <section id="report-root" data-endpoint="{{ route('reports.data', { id: report.id }) }}">
    <div id="panel-summary">{{ report.summary }}</div>
    <div id="panel-raw" class="d-none">@json(report.metrics)</div>
  </section>
  <script src="/js/report-page.js"></script>
@endsection
```

## localization and furigana

- `@t('file.key')`: translation in views (resolves without awaiting unless its arguments contain `await` or a `t()` call, in which case it compiles to `await t()` and marks the compiled view async)
- `@t('file.key', { name: user.name })`: with parameter interpolation
- `@ruby('漢字', 'かんじ')`: renders `<ruby>漢字<rt>かんじ</rt></ruby>`
- `@ruby('日本[にほん]語[ご]')`: parses inline bracket annotations into ruby tags

```html
<h1>@t('common.welcome', { name: user.name })</h1>
<p>@ruby('日本語[にほんご]')</p>
```

## forms and automatic csrf

the template compiler automatically injects the hidden `_csrf` input into every non GET `<form>` tag (GET forms are skipped) and adds the `<meta name="csrf-token">` tag into `<head>`.

```html
<form action="/login" method="POST" class="flex-column g-1">
  <!-- _csrf input is injected automatically by compiler -->
  <input type="email" name="email" value="{{ old('email') }}" required>
  <input type="password" name="password" required>
  <button type="submit">login</button>
</form>
```