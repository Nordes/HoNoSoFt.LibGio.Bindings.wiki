# GSettings
Full documentation on each method can be found at [https://developer.gnome.org/gio/stable/GSettings.html](https://developer.gnome.org/gio/stable/GSettings.html)


| Feature | Method name in lib | Implemented  | Int. Tests |
| ------ | --- | ------------- | ------------- |
| `g_settings_new()` | `new GSettings(string schemaId)` | YES  | YES |
| `g_settings_new_with_path` | `new GSettings(string schemaId, string path)` | YES  | YES | |
| `g_settings_new_with_backend` |  | NO  | NO |
| `g_settings_new_with_backend_and_path` | | NO | NO |
| `g_settings_new_full` | | NO  | NO |
| `g_settings_sync` | `Sync()` | YES | NO |
| `g_settings_get_value` | `GetValue()` | YES | NO |
| `g_settings_set_value` | `SetValue(...)`| NO | NO |
| `g_settings_is_writable` | `IsWritable(..)` | YES | NO |
| `g_settings_delay` | `Delay()` | YES | NO |
| `g_settings_apply` | `Apply()` | YES | NO |
| `g_settings_revert` | `Revert()` | YES | NO |
| `g_settings_get_has_unapplied` | `HasUnapplied()` | YES | NO |
| `g_settings_get_child` | `GetChild()` | YES | NO |
| `g_settings_reset` | `Reset()` | YES | YES |
| `g_settings_get_user_value` |  | NO | NO |
| `g_settings_get_default_value` | | NO | NO |
| `g_settings_list_schemas` | `ListSchemas(..)` **(Deprecated)** | YES | YES |
| `g_settings_list_relocatable_schemas` | | NO | NO |
| `g_settings_list_keys` | `ListKeys()` **Deprecated** | YES | YES |
| `g_settings_list_children` | `ListChildren()` | YES | YES |
| `g_settings_get_range` | **Deprecated** | NO | NO |
| `g_settings_range_check` | **Deprecated** | NO | NO |
| `g_settings_get` | | NO | NO |
| `g_settings_set` | | NO | NO |
| `g_settings_get_boolean` | `GetBoolean()` | YES | YES |
| `g_settings_set_boolean` | `SetBoolean()` | YES | YES |
| `g_settings_get_int` | `GetInt()` | YES | YES |
| `g_settings_set_int` | `SetInt()` | YES | YES |
| `g_settings_get_int64` | `GetInt64()` | YES | YES |
| `g_settings_set_int64` | `SetInt64()`| YES | YES |
| `g_settings_get_uint` | `GetUInt()` | YES | YES |
| `g_settings_set_uint` | `SetUInt()` | YES | YES |
| `g_settings_get_uint64` | `GetUInt64()`| YES | YES |
| `g_settings_set_uint64` | `SetUInt64()`| YES | YES |
| `g_settings_get_double` | `GetDouble()` | YES | YES |
| `g_settings_set_double` | `SetDouble()` | YES | YES |
| `g_settings_get_string` | `GetString()` | YES | YES |
| `g_settings_set_string` | `SetString()` | YES | YES |
| `g_settings_get_strv` | `GetStringV()` | YES | NO |
| `g_settings_set_strv` | **Bad impl.** | NO | NO |
| `g_settings_get_enum` | `GetEnum()` | YES | NO |
| `g_settings_set_enum` | `SetEnum()` | YES | NO |
| `g_settings_get_flags` | `GetFlags()` | YES | NO |
| `g_settings_set_flags` | `SetFlags()` | YES | NO |
| `(*GSettingsGetMapping)` | | NO | NO |
| `g_settings_get_mapped` | | NO | NO |
| `g_settings_bind` | | NO | NO |
| `g_settings_bind_with_mapping` | | NO | NO |
| `g_settings_bind_writable` | | NO | NO |
| `g_settings_unbind` | | NO | NO |
| `(*GSettingsBindSetMapping)` | | NO | NO |
| `(*GSettingsBindGetMapping)` | | NO | NO |
| `g_settings_create_action` | `CreateAction()` | YES | NO |
