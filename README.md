# ODIT Onyx Plugin SDK (`odit_sdk`)

Standalone Onyx package and `onyx new` project template for building sandboxed WebAssembly (`.wasm`) plugins for **Onyx Editor (`odit`)** outside the main `odit` repository.

## Quick Start

1. **Install the `odit-plugin` template** (already done if you ran `nu build.nu install` in `odit`):
   ```bash
   cp template/odit-plugin.json "${ONYX_PATH:-$HOME/.onyx}/tools/pkg_templates/odit-plugin.json"
   ```
2. **Scaffold a new plugin project anywhere:**
   ```bash
   onyx new odit-plugin my_plugin
   cd my_plugin
   ```
3. **Build & install your plugin into `~/.config/odit/plugins/`:**
   ```bash
   onyx run build.onyx -- install
   ```
4. **Open or hot-reload inside `odit`:**
   - Press `Ctrl+P` → **`Plugins: Reload All .wasm Plugins`**
   - Press `Ctrl+P` → **`Plugin: Open my_plugin.wasm`**

## Plugin Discovery Order in ODIT
ODIT automatically discovers `.wasm` plugins from:
1. `.odit/plugins/` (workspace-local dev overrides)
2. `~/.config/odit/plugins/` (user-installed plugins — survives `odit` upgrades)
3. `$ODIT_HOME/plugins/` (built-in plugins)

## SDK Highlights
- **Declarative lifecycle:** `@sdk.Plugin.{...}`, `@sdk.PluginInit`, `@sdk.PluginShutdown`, `@sdk.PluginEvent`, `@sdk.PluginRender`
- **Typed events:** `sdk.Event` union (`.Command`, `.ActiveFileChanged`, `.BufferModified`, `.CursorMoved`, `.DebugStateChanged`, ...)
- **Scoped UI macros:** `sdk.on_click(...) { ... }`, `sdk.card(...) { ... }`, `sdk.scroll_area(...) { ... }`, `sdk.clipped(...) { ... }`
- **Settings in `Ctrl+,`:** `sdk.register_setting(key, label, kind, default)`, `sdk.get_setting_f32 / _i32 / _bool / get_setting`
- **Audio playback:** `sdk.audio_load_memory(#file_contents "sfx.mp3", ".mp3")` + `sdk.audio_play(handle, vol)`
