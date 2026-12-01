# iot_devices.devices.GPIODevice

GPIO input and output devices built on libgpiod (the `gpiod` client).

Unlike gpiozero, libgpiod has no software PWM, so output values are treated
as on/off.  Pins named like `MOCK1` are served by a small in-process mock
(see [`mock`](mock/index.md#module-iot_devices.devices.GPIODevice.mock)) so the devices can be used and tested without hardware.

## Submodules

* [iot_devices.devices.GPIODevice.backend](backend/index.md)
* [iot_devices.devices.GPIODevice.mock](mock/index.md)

## Attributes

| [`WATCH_TIMEOUT`](#iot_devices.devices.GPIODevice.WATCH_TIMEOUT)           | How long an input watcher blocks for edge events before re-reading.   |
|----------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`gpio_config_schema`](#iot_devices.devices.GPIODevice.gpio_config_schema) |                                                                       |

## Classes

| [`GPIOOutput`](#iot_devices.devices.GPIODevice.GPIOOutput)   | represents exactly one "device".   |
|--------------------------------------------------------------|------------------------------------|
| [`GPIOInput`](#iot_devices.devices.GPIODevice.GPIOInput)     | represents exactly one "device".   |

## Package Contents

### iot_devices.devices.GPIODevice.WATCH_TIMEOUT *= 0.5*

How long an input watcher blocks for edge events before re-reading.

### iot_devices.devices.GPIODevice.gpio_config_schema

### *class* iot_devices.devices.GPIODevice.GPIOOutput(data: dict[str, Any], \*\*kw: Any)

Bases: [`iot_devices.device.Device`](../../device/index.md#iot_devices.device.Device)

represents exactly one "device".
should not be used to represent an interface to a large collection, use
one instance per device.

Note that this is meant to be subclassed twice.
Once by the actual driver, and again by the
host application, to detemine how to handle calls
made by the driver.

#### device_type *= 'GPIOOutput'*

Every device must have a unique device_type name

#### config_schema

Schema defining the config

#### upgrade_legacy_config_keys

\_\_init_\_ uses this to auto rename old config keys to new ones
if your device renames things.  They are type coerced according
to the schema too.

#### line *: [backend.ResolvedLine](backend/index.md#iot_devices.devices.GPIODevice.backend.ResolvedLine) | None* *= None*

#### request *: Any* *= None*

#### *static* discover_devices(config: dict[str, Any], current_device: object | None = None, intent: str = '', \*\*kwargs: Any) → dict[str, dict[str, Any]]

Discover a set of suggested configs that could
be used to build a new device.

Not required to be implemented and may just return {}

other than what the user provided them for,
unless the protocol does not actually reveal the secrets
to the server.

You do not want to autosuggest trying the same credentials
at bad.com that the user gave for example.com.

The suggested UI semantics for discover commands is
"Add a similar device" and "Reconfigure this device".

Reconfiguration should always be available as the user
might always want to take an existing device object and
swap out the actual physical device it connects to.

Kwargs is reserved for further hints on what kinds of
devices should be discovered.

Args:
: config: You may pass a partial config, or a completed
  : config to find other
    similar devices. The device should reuse as much
    of the given config as possible and logical,
    discarding anything that wouldn't  work with the
    selected device.
  <br/>
  current_device: May be set to the current version of a
  : device, if it is being used in a UI along the lines of
    suggesting how to further set up a partly configured
    device, or suggesting ways to add another
    similar device.
  <br/>
  kwargs: is reserved for further hints on what kinds
  : of devices should be discovered.
  <br/>
  intent: may be a hint as to what kind of config you are
  : > looking for.
    <br/>
    If it is "new", that means the host wants to add
    another similar device.  If it is "replace",
    the host wants to keep the same config
    but point at a different physical device.
    <br/>
    If it is "configure",  the host wants to look
    for alternate configurations available for the
    same exact device.
    <br/>
    If it is "step", the user wants to refine
    the existing config.

Returns:
: A dict of device data dicts that could be used
  to create a new device, indexed by a descriptive name.

#### on_before_close()

Subclass defined cleanup handler.

### *class* iot_devices.devices.GPIODevice.GPIOInput(data: dict[str, Any], \*\*kw: Any)

Bases: [`iot_devices.device.Device`](../../device/index.md#iot_devices.device.Device)

represents exactly one "device".
should not be used to represent an interface to a large collection, use
one instance per device.

Note that this is meant to be subclassed twice.
Once by the actual driver, and again by the
host application, to detemine how to handle calls
made by the driver.

#### device_type *= 'GPIOInput'*

Every device must have a unique device_type name

#### config_schema

Schema defining the config

#### upgrade_legacy_config_keys

\_\_init_\_ uses this to auto rename old config keys to new ones
if your device renames things.  They are type coerced according
to the schema too.

#### line *: [backend.ResolvedLine](backend/index.md#iot_devices.devices.GPIODevice.backend.ResolvedLine) | None* *= None*

#### request *: Any* *= None*

#### *static* discover_devices(config: dict[str, Any], current_device: object | None = None, intent: str = '', \*\*kwargs: Any) → dict[str, dict[str, Any]]

Discover a set of suggested configs that could
be used to build a new device.

Not required to be implemented and may just return {}

other than what the user provided them for,
unless the protocol does not actually reveal the secrets
to the server.

You do not want to autosuggest trying the same credentials
at bad.com that the user gave for example.com.

The suggested UI semantics for discover commands is
"Add a similar device" and "Reconfigure this device".

Reconfiguration should always be available as the user
might always want to take an existing device object and
swap out the actual physical device it connects to.

Kwargs is reserved for further hints on what kinds of
devices should be discovered.

Args:
: config: You may pass a partial config, or a completed
  : config to find other
    similar devices. The device should reuse as much
    of the given config as possible and logical,
    discarding anything that wouldn't  work with the
    selected device.
  <br/>
  current_device: May be set to the current version of a
  : device, if it is being used in a UI along the lines of
    suggesting how to further set up a partly configured
    device, or suggesting ways to add another
    similar device.
  <br/>
  kwargs: is reserved for further hints on what kinds
  : of devices should be discovered.
  <br/>
  intent: may be a hint as to what kind of config you are
  : > looking for.
    <br/>
    If it is "new", that means the host wants to add
    another similar device.  If it is "replace",
    the host wants to keep the same config
    but point at a different physical device.
    <br/>
    If it is "configure",  the host wants to look
    for alternate configurations available for the
    same exact device.
    <br/>
    If it is "step", the user wants to refine
    the existing config.

Returns:
: A dict of device data dicts that could be used
  to create a new device, indexed by a descriptive name.

#### test_val(x: bool)

Drive the underlying mock pin.  Mock pins only.

#### on_before_close()

Subclass defined cleanup handler.
