# GSettings
Full documentation on each method can be found at [https://developer.gnome.org/gio/stable/GSettings.html](https://developer.gnome.org/gio/stable/GSettings.html)


| Feature | Method name in lib | Implemented  | Int. Tests |
| ------ | --- | ------------- | ------------- |
| `g_settings_new()` | `new GSettings(string schemaId)` | [checkbox:checked]  | [checkbox:checked] |
| `g_settings_new_with_path` | `new GSettings(string schemaId, string path)` | [x]  | [x] | |
| `g_settings_new_with_backend` |  | [o]  | [o] |
| `g_settings_new_with_backend_and_path` | | [o]  | [o] |
| `g_settings_new_full` | | [o]  | [o] |
| `g_settings_sync` | | [o]  | [o] |
