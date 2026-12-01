# iot_devices.tui_dash._\_main_\_

## Attributes

| [`dev_to_widgets`](#iot_devices.tui_dash.__main__.dev_to_widgets)     |    |
|-----------------------------------------------------------------------|----|
| [`point_to_widgets`](#iot_devices.tui_dash.__main__.point_to_widgets) |    |
| [`host`](#iot_devices.tui_dash.__main__.host)                         |    |
| [`log`](#iot_devices.tui_dash.__main__.log)                           |    |
| [`devices_screen`](#iot_devices.tui_dash.__main__.devices_screen)     |    |
| [`config`](#iot_devices.tui_dash.__main__.config)                     |    |
| [`CONFIG_FILE`](#iot_devices.tui_dash.__main__.CONFIG_FILE)           |    |

## Classes

| [`Host`](#iot_devices.tui_dash.__main__.Host)                                         |                                                          |
|---------------------------------------------------------------------------------------|----------------------------------------------------------|
| [`OneDataPointWidget`](#iot_devices.tui_dash.__main__.OneDataPointWidget)             |                                                          |
| [`OneDeviceDashboardWidget`](#iot_devices.tui_dash.__main__.OneDeviceDashboardWidget) |                                                          |
| [`Header`](#iot_devices.tui_dash.__main__.Header)                                     |                                                          |
| [`Footer`](#iot_devices.tui_dash.__main__.Footer)                                     |                                                          |
| [`DevicesGrid`](#iot_devices.tui_dash.__main__.DevicesGrid)                           |                                                          |
| [`TweetScreen`](#iot_devices.tui_dash.__main__.TweetScreen)                           |                                                          |
| [`ConfirmScreen`](#iot_devices.tui_dash.__main__.ConfirmScreen)                       |                                                          |
| [`ErrorScreen`](#iot_devices.tui_dash.__main__.ErrorScreen)                           | Splash dialog shown when saving a device fails.          |
| [`DeviceEditScreen`](#iot_devices.tui_dash.__main__.DeviceEditScreen)                 | Schema-driven editor for one device's config.            |
| [`AddDeviceTypeScreen`](#iot_devices.tui_dash.__main__.AddDeviceTypeScreen)           | Screen for choosing the type of a new device.            |
| [`DeviceConfigScreen`](#iot_devices.tui_dash.__main__.DeviceConfigScreen)             | Screen for adding, editing, and deleting device configs. |
| [`LayoutApp`](#iot_devices.tui_dash.__main__.LayoutApp)                               |                                                          |

## Functions

| [`_normalize_schema`](#iot_devices.tui_dash.__main__._normalize_schema)(→ dict[str, Any])     | Get a normalized, editor-friendly schema for a device class.   |
|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| [`save_config_file`](#iot_devices.tui_dash.__main__.save_config_file)(→ None)                 | Write the current config out to the active TOML file.          |
| [`_remove_dashboard_widget`](#iot_devices.tui_dash.__main__._remove_dashboard_widget)(→ None) |                                                                |
| [`apply_device_config`](#iot_devices.tui_dash.__main__.apply_device_config)(→ str | None)     | Save config, then destroy and recreate the affected device.    |
| [`remove_device`](#iot_devices.tui_dash.__main__.remove_device)(→ None)                       |                                                                |
| [`main`](#iot_devices.tui_dash.__main__.main)()                                               |                                                                |

## Module Contents

### iot_devices.tui_dash._\_main_\_.dev_to_widgets

### iot_devices.tui_dash._\_main_\_.point_to_widgets

### *class* iot_devices.tui_dash._\_main_\_.Host

Bases: [`iot_devices.host.simple_host.SimpleHost`](../../host/simple_host/index.md#iot_devices.host.simple_host.SimpleHost)

#### get_config_for_device(parent_device: Any | None, full_device_name: str)

When a device wants to add a subdevice,
The host can give it extra config

#### set_data_point(name: str, value: int | float | str | bytes | collections.abc.Mapping[str, Any] | list[Any], timestamp: float | None = None, annotation: Any | None = None, force_push_on_repeat: bool = False)

This is how devices send data to hosts

#### numeric_data_point(device: str, name: str, , min: float | None = None, max: float | None = None, hi: float | None = None, lo: float | None = None, default: float | None = None, description: str = '', unit: str = '', handler: collections.abc.Callable[[float, float, Any], Any] | None = None, interval: float = 0, subtype: str = '', writable: bool = True, dashboard: bool = True, \*\*kwargs: Any)

#### on_before_device_added(name: str, device: [iot_devices.host.simple_host.SimpleHostDeviceContainer](../../host/simple_host/index.md#iot_devices.host.simple_host.SimpleHostDeviceContainer), \*args: Any, \*\*kwargs: Any)

#### on_device_error(device: [iot_devices.host.host.DeviceHostContainer](../../host/host/index.md#iot_devices.host.host.DeviceHostContainer), error: str)

### iot_devices.tui_dash._\_main_\_.host

### *class* iot_devices.tui_dash._\_main_\_.OneDataPointWidget(devname: str, pointname: str, point_type: str, point_subtype: str)

Bases: `textual.widget.Widget`

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    OneDataPointWidget {
        border: solid $accent;
        text-wrap: wrap;
        width: 100%;
        height: auto;
        layout: vertical;
    }
    """
```

</details>

#### header

#### val_display

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash._\_main_\_.OneDeviceDashboardWidget(device: [iot_devices.host.simple_host.SimpleHostDeviceContainer](../../host/simple_host/index.md#iot_devices.host.simple_host.SimpleHostDeviceContainer))

Bases: `textual.widget.Widget`

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    OneDeviceDashboardWidget {
        border: solid $accent;
        text-wrap: wrap;
        width: 28;
        margin: 1;
        height: auto;
        layout: vertical;
    }
    """
```

</details>

#### device

#### header

#### scroll

#### \_pending_points *: list[[OneDataPointWidget](#iot_devices.tui_dash.__main__.OneDataPointWidget)]* *= []*

#### queue_point(widget: [OneDataPointWidget](#iot_devices.tui_dash.__main__.OneDataPointWidget)) → None

#### on_mount() → None

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash._\_main_\_.Header

Bases: `textual.widgets.Placeholder`

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    Header {
        height: 1;
        dock: top;
    }
    """
```

</details>

### *class* iot_devices.tui_dash._\_main_\_.Footer

Bases: `textual.widgets.Placeholder`

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    Footer {
        height: 1;
        dock: bottom;
    }
    """
```

</details>

### *class* iot_devices.tui_dash._\_main_\_.DevicesGrid

Bases: `textual.widget.Widget`

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    DevicesGrid {
    layout: grid;
    width: 100%;
    grid-size: 5;
    }
    """
```

</details>

### iot_devices.tui_dash._\_main_\_.log

### *class* iot_devices.tui_dash._\_main_\_.TweetScreen

Bases: `textual.screen.Screen`

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    TweetScreen {
    border: solid $accent;
    }
    #config-btn {
        dock: bottom;
        height: 3;
        width: 100%;
    }
    """
```

</details>

#### devs

#### on_mount() → None

#### compose() → textual.app.ComposeResult

#### \_open_config() → None

### iot_devices.tui_dash._\_main_\_.devices_screen

### iot_devices.tui_dash._\_main_\_.config

### iot_devices.tui_dash._\_main_\_.CONFIG_FILE *= 'tui-dash.toml'*

### iot_devices.tui_dash._\_main_\_.\_normalize_schema(cls: Any, old_config: dict[str, Any]) → dict[str, Any]

Get a normalized, editor-friendly schema for a device class.

### iot_devices.tui_dash._\_main_\_.save_config_file() → None

Write the current config out to the active TOML file.

### iot_devices.tui_dash._\_main_\_.\_remove_dashboard_widget(name: str) → None

### iot_devices.tui_dash._\_main_\_.apply_device_config(old_name: str | None, data: dict[str, Any], is_new: bool) → str | None

Save config, then destroy and recreate the affected device.

Returns an error message on failure, or None on success. The caller
displays errors to the user; they are intentionally NOT logged since
the main-page RichLog sits behind modal settings panes where it can't
be seen.

### iot_devices.tui_dash._\_main_\_.remove_device(name: str) → None

### *class* iot_devices.tui_dash._\_main_\_.ConfirmScreen(message: str)

Bases: `textual.screen.ModalScreen`[`bool`]

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    ConfirmScreen {
        align: center middle;
    }
    #confirm-box {
        width: auto;
        height: auto;
        border: round $error;
        background: $surface;
        padding: 1 2;
    }
    #confirm-buttons {
        height: auto;
        margin-top: 1;
    }
    #confirm-buttons Button {
        margin-right: 1;
    }
    """
```

</details>

#### message

#### compose() → textual.app.ComposeResult

#### \_yes() → None

#### \_no() → None

### *class* iot_devices.tui_dash._\_main_\_.ErrorScreen(message: str)

Bases: `textual.screen.ModalScreen`

Splash dialog shown when saving a device fails.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    ErrorScreen {
        align: center middle;
    }
    #error-box {
        width: auto;
        max-width: 80%;
        height: auto;
        border: round $error;
        background: $surface;
        padding: 1 2;
    }
    #error-buttons {
        height: auto;
        margin-top: 1;
    }
    #error-buttons Button {
        margin-right: 1;
    }
    """
```

</details>

#### BINDINGS *= [('escape', 'dismiss', 'Dismiss')]*

#### message

#### compose() → textual.app.ComposeResult

#### \_ok() → None

#### action_dismiss() → None

### *class* iot_devices.tui_dash._\_main_\_.DeviceEditScreen(original_name: str | None, data: dict[str, Any], cls: Any = None, is_new: bool = False)

Bases: `textual.screen.ModalScreen`

Schema-driven editor for one device's config.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    DeviceEditScreen {
        align: center middle;
    }
    #edit-box {
        width: 90%;
        max-width: 100;
        height: 90%;
        border: round $accent;
        background: $surface;
        padding: 1 2;
    }
    #edit-form-scroll {
        height: 1fr;
        border: heavy $primary;
    }
    #edit-buttons {
        height: auto;
        margin-top: 1;
    }
    #edit-buttons Button {
        margin-right: 1;
    }
    """
```

</details>

#### BINDINGS *= [('escape', 'cancel', 'Cancel')]*

#### original_name

#### is_new *= False*

#### dev_cls *= None*

#### schema

#### form

#### compose() → textual.app.ComposeResult

#### \_save() → None

#### \_cancel() → None

#### action_cancel() → None

### *class* iot_devices.tui_dash._\_main_\_.AddDeviceTypeScreen

Bases: `textual.screen.ModalScreen`

Screen for choosing the type of a new device.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    AddDeviceTypeScreen {
        align: center middle;
    }
    #type-box {
        width: 60;
        height: auto;
        border: round $accent;
        background: $surface;
        padding: 1 2;
    }
    #new-type {
        margin-bottom: 1;
    }
    """
```

</details>

#### compose() → textual.app.ComposeResult

#### \_chosen(event: textual.widgets.Select.Changed) → None

#### \_cancel() → None

### *class* iot_devices.tui_dash._\_main_\_.DeviceConfigScreen

Bases: `textual.screen.ModalScreen`

Screen for adding, editing, and deleting device configs.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    DeviceConfigScreen {
        align: center middle;
    }
    #config-box {
        width: 70;
        height: 70%;
        border: round $accent;
        background: $surface;
        padding: 1 2;
    }
    #device-list {
        height: 1fr;
        border: heavy $primary;
    }
    #config-buttons {
        height: auto;
        margin-top: 1;
    }
    #config-buttons Button {
        margin-right: 1;
    }
    """
```

</details>

#### \_items *: dict[textual.widgets.ListItem, dict[str, Any]]*

#### compose() → textual.app.ComposeResult

#### *async* on_screen_resume() → None

#### *async* \_refresh_list() → None

#### \_selected_config() → dict[str, Any] | None

#### \_edit(d: dict[str, Any]) → None

#### \_open_selected() → None

#### \_edit_btn() → None

#### \_add() → None

#### \_delete() → None

#### \_close() → None

### *class* iot_devices.tui_dash._\_main_\_.LayoutApp

Bases: `textual.app.App`

#### BINDINGS *= [('up', 'move_up', 'Up'), ('down', 'move_down', 'Down'), ('c', 'open_config', 'Device config')]*

#### action_open_config() → None

#### *async* on_mount() → None

### iot_devices.tui_dash._\_main_\_.main()
