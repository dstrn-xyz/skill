# native bridge and plugins

dframework allows packaging web applications as native mobile (iOS, Android) and desktop (Tauri) binaries with access to native platform APIs through `dNative`.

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
- if a native file is omitted or fails on a given platform, the framework automatically executes the javascript reference implementation in the webview
- generate a new plugin scaffold with: `dstrn make:plugin <name>`

## native cli tools

- `dstrn simulate --ios`: boots iOS simulator and attaches dev server
- `dstrn simulate --android`: boots Android emulator with localhost forwarding
- `dstrn simulate --desktop`: opens Tauri desktop testing window
- `dstrn build --[ios|android|desktop]`: produces production binaries
- `dstrn native:doctor`: verifies build tools, SDKs, and plugin wiring