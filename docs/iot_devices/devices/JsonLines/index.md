# iot_devices.devices.JsonLines

Base class for devices that exchange JSON packets with a remote peer.

A concrete device only needs to implement
[`JsonLinesDevice.push_json()`](#iot_devices.devices.JsonLines.JsonLinesDevice.push_json) and call
[`JsonLinesDevice.on_json()`](#iot_devices.devices.JsonLines.JsonLinesDevice.on_json) with every packet it receives.

## Submodules

* [iot_devices.devices.JsonLines.serial](serial/index.md)
* [iot_devices.devices.JsonLines.udp](udp/index.md)

## Attributes

| [`logger`](#iot_devices.devices.JsonLines.logger)                       |                                                                  |
|-------------------------------------------------------------------------|------------------------------------------------------------------|
| [`REMOTE_ANNOTATION`](#iot_devices.devices.JsonLines.REMOTE_ANNOTATION) | Annotation used for values that came from the remote peer.       |
| [`TRIGGER_SUBTYPES`](#iot_devices.devices.JsonLines.TRIGGER_SUBTYPES)   | Subtypes representing one-shot events that must not be replayed. |
| [`config_schema`](#iot_devices.devices.JsonLines.config_schema)         |                                                                  |

## Classes

| [`KeyConfig`](#iot_devices.devices.JsonLines.KeyConfig)             | Configuration for one key in the exchanged JSON packets.   |
|---------------------------------------------------------------------|------------------------------------------------------------|
| [`JsonLinesDevice`](#iot_devices.devices.JsonLines.JsonLinesDevice) | Base class for a family of JSON key/value devices.         |

## Functions

| [`extended_config_schema`](#iot_devices.devices.JsonLines.extended_config_schema)(→ dict[str, Any])   | Return the base config schema with extra top level properties.   |
|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|

## Package Contents

### iot_devices.devices.JsonLines.logger

### iot_devices.devices.JsonLines.REMOTE_ANNOTATION *= 'FromRemoteDevice'*

Annotation used for values that came from the remote peer.

Values set with this annotation are not echoed back to the peer unless
the `echo` config option is enabled.

### iot_devices.devices.JsonLines.TRIGGER_SUBTYPES *= ('bang', 'trigger')*

Subtypes representing one-shot events that must not be replayed.

### *class* iot_devices.devices.JsonLines.KeyConfig

Bases: `TypedDict`

Configuration for one key in the exchanged JSON packets.

#### local_name *: str*

#### type *: str*

#### subtype *: NotRequired[str]*

#### output *: NotRequired[bool]*

#### min *: NotRequired[float]*

#### max *: NotRequired[float]*

#### unit *: NotRequired[str]*

### iot_devices.devices.JsonLines.config_schema *: dict[str, Any]*

### iot_devices.devices.JsonLines.extended_config_schema(\*\*extra_properties: Any) → dict[str, Any]

Return the base config schema with extra top level properties.

Subclasses use this so they only have to describe the options their
transport adds, rather than repeating the shared `keys`,
rate limiting and echo options.

Args:
: ```
  **
  ```
  <br/>
  extra_properties: JSON schema fragments to add, keyed by the
  : property name.

### *class* iot_devices.devices.JsonLines.JsonLinesDevice(config: dict[str, Any], \*\*kw: Any)

Bases: [`iot_devices.device.Device`](../../device/index.md#iot_devices.device.Device)

Base class for a family of JSON key/value devices.

Subclasses implement [`push_json()`](#iot_devices.devices.JsonLines.JsonLinesDevice.push_json) to transmit a packet and call
[`on_json()`](#iot_devices.devices.JsonLines.JsonLinesDevice.on_json) for every packet received.  All rate limiting,
echo suppression and reconnect state handling is done here.

Each entry in the `keys` config maps a remote JSON key name to a
local datapoint.  Keys marked `output` become writable datapoints
whose values are pushed to the peer; all other keys are read only and
are only ever written by incoming packets.

#### device_type *= 'JsonLinesDevice'*

Every device must have a unique device_type name

#### config_schema

Schema defining the config

#### lock

#### outgoing *: dict[str, Any]*

#### scheduled_flush *: scullery.scheduling.Event | None* *= None*

#### rate_limit

#### burst

#### echo

#### ratelimiter

#### send_heartbeat_interval

#### expect_heartbeat_interval

#### keys

#### local_to_remote *: dict[str, str]*

#### on_json(data: collections.abc.Mapping[str, Any]) → None

Handle one JSON packet received from the remote peer.

Any queued outgoing value for a received key is discarded, so a
value from the peer always overwrites one waiting to be sent.
The received value is then stored in the matching local
datapoint.

#### discard_pending() → None

Drop any values waiting to be sent to the peer.

Subclasses call this when they (re)connect, because the peer is
resynced from [`get_state()`](#iot_devices.devices.JsonLines.JsonLinesDevice.get_state) instead.  This also stops
one-shot `bang`/`trigger` values from being delivered late.

#### get_state() → dict[str, Any]

Return the current state of every output datapoint.

This is meant to be sent to the peer when reconnecting so it can
be resynced.  One-shot `bang`/`trigger` outputs are skipped,
as they represent events that must not be replayed.

#### *abstractmethod* push_json(data: collections.abc.Mapping[str, Any]) → None

Send a JSON-serializable packet to the remote peer.

Subclasses must implement this.

#### on_before_close() → None

Subclass defined cleanup handler.
