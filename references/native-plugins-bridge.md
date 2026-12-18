# native bridge and plugins

dframework allows packaging web applications as native mobile (iOS, Android) and desktop (Tauri) binaries with access to native platform APIs through `dNative`.

## runtime lifecycle and source of truth

native builds involve three locations. never confuse them:

1. **framework runtime templates** ship in the framework package (`node_modules/@dstrn/framework/runtimes/<platform>`, or the framework repo `runtimes/`). these are the master ios, android, and desktop shell projects. never edit them from a user project.
2. **project runtime copy** at `native/runtimes/<platform>` in the user project. copied once from the master template when missing (during init, or on first simulate/build for that platform) and never recopied over an existing copy. this is the only user copy: its template files are directly editable and edits persist across `dstrn simulate` and `dstrn build`, while injection owned files are regenerated. a manifest at `native/runtimes/<platform>/.dframework-runtime.json` records the template file hashes and must never be hand edited. during `dstrn init` the copied project artefacts are renamed from the resolved configured name, sanitized to a valid identifier: the ios folder, `.xcodeproj`, scheme, and entitlements file plus the pbxproj product and target names, android `rootProject.name`, and desktop tauri `productName` and window title; android `namespace` and `applicationId` change only when explicitly configured, since they are install identity rather than display names.
3. **build outputs** at `native/builds/<platform>`. generated output, gitignored.

on every `dstrn simulate` and `dstrn build`, the framework injects project configuration into the project runtime copy in place before compiling: app identity (name, identifier, version, build, orientation, android permissions, optional `ios.teamId`), theme, splash, target url and allowed origins, icon sizes generated from the resolved per platform icon, the complete `native/static/` site copied into each platform static directory (asset paths rewritten, compiled `dstrn.css`/`dstrn.js` shipped when referenced), plus the generated bridge polyfill and plugin dispatchers built from `native/plugins/`. injection owns and overwrites these files every run, including the identity and shell files it splices (`Info.plist`, `project.pbxproj`, `AndroidManifest.xml`, `build.gradle`, `strings.xml`, `themes.xml`, `tauri.conf.json`, `ViewController.swift`, `MainActivity.kt`), so editing them is futile.

**edit the template files directly in `native/runtimes/<platform>/`** for runtime shell or webview changes; they persist across simulate and build. never edit the injection owned files, including identity files (`Info.plist`, `project.pbxproj`, `AndroidManifest.xml`, `build.gradle`, `strings.xml`, `themes.xml`, `tauri.conf.json`), injected shell values in `ViewController.swift`/`MainActivity.kt`, per platform static copies (ios `dframework/static/index.html`, android `assets/static/index.html`, desktop `dist/`), generated icon outputs, and generated files (`bridge.js`, `Plugins.swift`, `Plugins.kt`, `plugins.rs`): they are overwritten on the next simulate/build. never hand edit `native/runtimes/<platform>/.dframework-runtime.json` either, it records template hashes. every native concern has exactly one user editable source:

| change | edit this | never this |
| ------ | --------- | ---------- |
| app name, identifier, version, build, orientation, permissions, theme, splash, target url, ios signing team | `config/native.js` | `Info.plist`, `build.gradle`, `AndroidManifest.xml`, `strings.xml`, `themes.xml`, `tauri.conf.json`, `project.pbxproj` |
| app icon | `native/assets/icon.png` or the optional `ios.icon`/`android.icon`/`desktop.icon` blocks in `config/native.js` (ios accepts an `.icon` bundle) | generated icon sizes in the runtime copy |
| offline/static fallback page | `native/static/index.html` (one copy, all platforms) | per platform `static/index.html` in `native/runtimes/` |
| new native capability | `native/plugins/<name>/` four file convention below | generated `Plugins.*` dispatchers in the runtime copy |
| runtime shell/webview customization | the matching template file in `native/runtimes/<platform>/` (direct edit, kept across simulate and build) | injection owned files in the runtime copy (identity, generated, static copies, icon outputs) |
| native shell/webview behavior itself | framework runtime templates in the framework package (framework change, pulled with `dstrn native:update`) | injection owned files under `native/runtimes/` in the user project |

## icon resolution

the app icon resolves per platform: `ios.icon`/`android.icon`/`desktop.icon` first, then the global `icon` block, then `native/assets/icon.png`, then the framework default. each platform block accepts `source` and falls back to the global block when omitted; `background` and `padding` stay global-only. splash keeps using the global `icon`/`splash` settings. the launch background on ios, android, and desktop uses `theme.background`, falling back to `splash.background` when `theme.background` is unset, even when `splash.enabled` is false; `splash.*` controls the splash where supported (ios overlay with icon and fade, android window background only, no android or desktop icon splash). on ios the source may be an icon composer `.icon` bundle directory containing `icon.json`: the bundle is placed loose in the ios source folder as `AppIcon.icon` and registered in the xcode project resources (never inside `Assets.xcassets`, which actool does not read icon stacks from), while a single-size fallback appiconset is still generated for older xcode and ios versions; a directory without a valid `icon.json` warns and falls back to generated sizes alone. android and desktop always need a raster source.

## direct runtime edits and the manifest

`native/runtimes/<platform>/` is the only copy of the runtime in the project, so edit its template files directly. your edits persist across simulate/build. injection still overwrites the files it owns (see above), so confine edits to the template files it does not splice. a manifest at `native/runtimes/<platform>/.dframework-runtime.json` records the shipped template hashes for each tracked template file: it is how the framework tells your edits apart from upstream changes, and it must never be hand edited.

## native:update

`dstrn native:update [--ios|--android|--desktop]` reconciles the project runtime copy with the shipped templates (the copy is created from the templates when missing): files you did not touch refresh, files you modified stay untouched (and are reported as conflicts when upstream also changed, exit 1), new upstream files are copied in (an existing different local file is a conflict), upstream deleted files you did not touch are removed (a deleted file you modified is kept and reported as a conflict), and missing files you deleted are reported rather than silently restored.

## calling native apis

the `dNative` object is globally available across all platforms (web, iOS, Android, Desktop):

```javascript
// device metadata
const platform = await dNative.device.platform(); // 'ios', 'android', 'desktop', 'web'
const model = await dNative.device.model();

// secure device keypair and signatures
const { publicKey } = await dNative.crypto.generate();
const { signature } = await dNative.crypto.sign('payload-base64');

// device session and persistence
await dNative.auth.setSession('session-token-123');
const session = await dNative.auth.getSession();

// generic key value storage
await dNative.storage.set('theme', 'dark');
const theme = await dNative.storage.get('theme');

// local notification
const permission = await dNative.notifications.requestPermission();
if (permission === 'granted') {
  await dNative.notifications.show('sync complete', 'all items updated', 'sync-10');
}

// audio playback with system media session controls
await dNative.audio.load('https://example.com/audio.mp3');
await dNative.audio.setMetadata('song title', 'artist name', 'album', 240);
await dNative.audio.play();

// haptic feedback and vibrations
await dNative.haptics.impact('light');
await dNative.haptics.notification('success');
await dNative.haptics.selection();
await dNative.haptics.vibrate(40);
```

## core plugins overview

- `auth`: device session management and key value persistence (`setSession`, `getSession`, `clearSession`, `db_get`, `db_set`)
- `device`: read only platform metadata (`name`, `model`, `platform`)
- `storage`: generic key value store for preferences (`set`, `get`, `remove`)
- `crypto`: hardware backed ECDSA P-256 keypairs, signatures, and SHA-256 digests
- `audio`: single track media playback with lock screen and notification controls
- `notifications`: local push notifications with permission handling and cancellation by id
- `haptics`: tactile feedback and device vibration (`impact`, `notification`, `selection`, `vibrate`)

bundled framework components (`d-toggle`, `d-checkbox`, `d-radiobutton`, `d-slider`, `d-dropdown`, `d-calendar`, `d-context-menu`, `d-icon-button`, `d-hold-button`, `d-otp`, `d-text-input`, `d-form`, and all `static form = true` components on validation errors, `showError()`, or post mount `error` property and `error` attribute updates) automatically trigger feedback through `window.haptic()`, with 80ms deduplication cooldown and `[haptic="false"]` container opt out.

## zero config plugin architecture

plugins live under `native/plugins/<name>/` and support up to four files:

- `index.js` (required): javascript reference implementation returning an object of methods (`return { method() { } };`) and universal web fallback
- `Plugin.swift` (optional): native iOS implementation (`class Plugin { weak var bridge: Bridge?; init(bridge: Bridge?); func handle(method, params, callId) }`)
- `Plugin.kt` (optional): native Android implementation (`class Plugin(context: Context, bridge: Bridge) { fun handle(method, args, callId) }`)
- `Plugin.rs` (optional): native Desktop Tauri implementation (`pub fn handle(method: &str, params: &Value) -> (bool, Value, Value)`)

### method matching and fallback

- `index.js` is the source of truth for method names and contracts
- registration and fallback are per method, not per file: a method the native implementation provides for a platform is routed to native code, and a method with no native implementation on that platform (the native file is omitted, or the file exists but does not implement that method) automatically executes the javascript reference implementation for that method in the webview
- generate a new plugin scaffold with: `dstrn make:plugin <name>`

## native cli tools

- `dstrn simulate --ios`: boots iOS simulator and attaches dev server
- `dstrn simulate --android`: boots Android emulator with localhost forwarding
- `dstrn simulate --desktop`: opens Tauri desktop testing window
- `dstrn build --[ios|android|desktop]`: produces production binaries
- `dstrn native:update`: reconciles the runtime copy with the framework templates, keeping your edits and reporting conflicts
- `dstrn native:doctor`: verifies build tools, SDKs, and plugin wiring