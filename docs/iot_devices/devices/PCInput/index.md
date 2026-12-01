# iot_devices.devices.PCInput

Local PC input devices (keyboards, mice, etc) via python-evdev.

One device represents every Linux evdev input device whose
`"<path> <name> <phys>"` string matches a keyword filter.  Key and
button presses are exposed through the `key_event` string datapoint,
while axis, relative and switch events are exposed as numeric
datapoints that are created on first use.

Devices are only ever opened read-only, so neither write access nor an
exclusive grab is needed.  A background thread periodically rescans
`/dev/input`, so devices may be plugged in or unplugged at any time.

## Attributes

| [`logger`](#iot_devices.devices.PCInput.logger)                               |                                                                    |
|-------------------------------------------------------------------------------|--------------------------------------------------------------------|
| [`INPUT_DEVICE_GLOB`](#iot_devices.devices.PCInput.INPUT_DEVICE_GLOB)         | Where the kernel exposes evdev input device nodes.                 |
| [`POLL_INTERVAL`](#iot_devices.devices.PCInput.POLL_INTERVAL)                 | How long a device reader waits for events between shutdown checks. |
| [`DEFAULT_SCAN_INTERVAL`](#iot_devices.devices.PCInput.DEFAULT_SCAN_INTERVAL) | Default number of seconds between scans for new devices.           |
| [`KEY_EVENT_DATAPPOINT`](#iot_devices.devices.PCInput.KEY_EVENT_DATAPPOINT)   |                                                                    |
| [`CONNECTED_DATAPPOINT`](#iot_devices.devices.PCInput.CONNECTED_DATAPPOINT)   |                                                                    |

## Classes

| [`PCInputDevice`](#iot_devices.devices.PCInput.PCInputDevice)   | Aggregate local evdev input devices matching a keyword filter.   |
|-----------------------------------------------------------------|------------------------------------------------------------------|

## Package Contents

### iot_devices.devices.PCInput.logger

### iot_devices.devices.PCInput.INPUT_DEVICE_GLOB *= '/dev/input/event\*'*

Where the kernel exposes evdev input device nodes.

### iot_devices.devices.PCInput.POLL_INTERVAL *= 5.0*

How long a device reader waits for events between shutdown checks.

### iot_devices.devices.PCInput.DEFAULT_SCAN_INTERVAL *= 15.0*

Default number of seconds between scans for new devices.

### iot_devices.devices.PCInput.KEY_EVENT_DATAPPOINT *= 'key_event'*

### iot_devices.devices.PCInput.CONNECTED_DATAPPOINT *= 'connected'*

### *class* iot_devices.devices.PCInput.PCInputDevice(config: dict[str, Any], \*\*kw: Any)

Bases: [`iot_devices.device.Device`](../../device/index.md#iot_devices.device.Device)

Aggregate local evdev input devices matching a keyword filter.

The `device_filter` config is split on whitespace, and a device
matches when every keyword appears, case insensitively, in its
full `"<path> <name> <phys>"` string.  A blank filter matches
every device.

Datapoints:

`key_event`
: String.  Set to `<name>_down` or `<name>_up` (for example
  `key_a_down`) for every `key_` or `btn_` event.  Repeat
  events count as down.

`connected`
: Numeric.  How many matching devices are currently open.

`<event code>`
: One numeric datapoint per `abs`, `rel` or `sw` event
  code seen (`abs_x`, `rel_wheel`, `sw_lid`, …), created
  the first time such an event arrives.

#### device_type *= 'PCInputDevice'*

Every device must have a unique device_type name

#### config_schema

Schema defining the config

#### lock

#### keywords *: list[str]*

#### scan_interval

#### on_before_close() → None

Subclass defined cleanup handler.
