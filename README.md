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

## SDK Highlights (ABI v1.1.0)
- **Declarative lifecycle:** `@sdk.Plugin.{...}`, `@sdk.PluginInit`, `@sdk.PluginShutdown`, `@sdk.PluginEvent`, `@sdk.PluginRender`
- **Typed events:** `sdk.Event` union (`.Command`, `.ActiveFileChanged`, `.BufferModified`, `.CursorMoved`, `.DebugStateChanged`, ...)
- **Editor editing & selection:** `sdk.editor_insert_text`, `sdk.editor_get_selection`, `sdk.editor_replace_range`, `sdk.editor_save`
- **UI & layout:** `sdk.vstack`, `sdk.hstack`, `sdk.checkbox`, `sdk.slider_f32`, `sdk.draw_text_wrapped`, `sdk.tooltip`, `sdk.ui_scale`, `sdk.table_row_y`, `sdk.is_clicked` / `is_double_clicked` / `is_hovered`
- **Scoped UI macros:** `sdk.on_click(...) { ... }`, `sdk.card(...) { ... }`, `sdk.scroll_area(...) { ... }`, `sdk.clipped(...) { ... }`, `sdk.table(...) { ... }`
- **Global plugin storage, clipboard & URLs:** `sdk.storage_read` / `storage_write` / `storage_delete` (`~/.config/odit/plugin_data/<id>/`), `sdk.get_clipboard` / `set_clipboard`, `sdk.open_url`
- **Workspace & async HTTP:** `sdk.workspace_file_exists`, `workspace_delete_file`, `workspace_mkdir`, `sdk.http_fetch(url)` (stream via `proc_poll`/`proc_read`)
- **Settings in `Ctrl+,`:** `sdk.register_setting(key, label, kind, default)`, `sdk.get_setting_f32 / _i32 / _bool / get_setting`
- **Media:** `sdk.texture_load_memory(#file_contents "icon.png", ".png")`, `sdk.audio_load_memory(#file_contents "sfx.mp3", ".mp3")` + `sdk.audio_play(handle, vol)`
