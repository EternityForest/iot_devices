# iot_devices.devices.JsonLines.serial

JSON lines device that talks over a serial port.

The device watches a glob for serial devices, opens the first one it
finds and speaks newline delimited JSON over it.  Both `\n` and
`\r\n` line endings are accepted.  Lines that are not valid JSON are
ignored, and lines beginning with `#` are printed to the host, which
makes it easy to add debug output to a microcontroller firmware.

## Attributes

| [`MAX_LINE_BYTES`](#iot_devices.devices.JsonLines.serial.MAX_LINE_BYTES)   | Largest partial line buffered before it is assumed to be garbage.   |
|----------------------------------------------------------------------------|---------------------------------------------------------------------|

## Classes

| [`SerialJsonLines`](#iot_devices.devices.JsonLines.serial.SerialJsonLines)   | Talk JSON lines over a serial port found by globbing a pattern.   |
|------------------------------------------------------------------------------|-------------------------------------------------------------------|

## Module Contents

### iot_devices.devices.JsonLines.serial.MAX_LINE_BYTES *= 65536*

Largest partial line buffered before it is assumed to be garbage.

### *class* iot_devices.devices.JsonLines.serial.SerialJsonLines(config: dict[str, Any], \*\*kw: Any)

Bases: [`iot_devices.devices.JsonLines.JsonLinesDevice`](../index.md#iot_devices.devices.JsonLines.JsonLinesDevice)

Talk JSON lines over a serial port found by globbing a pattern.

The JSON Lines family allows you to communicate over various transports
using lines of JSON.

Each entry in the `keys` config maps a remote JSON key name to a
local datapoint.

Keys marked `output` become writable datapoints
whose values are pushed to the peer; all other keys are read only and
are only ever written by incoming packets.

The device keeps a background thread that finds the first file
matching `serial_glob`, opens it, and retries forever.  If the
port disappears (for example a USB adapter is unplugged) the thread
notices, closes the port, and waits for it to come back.

#### device_type *= 'SerialJsonLines'*

#### config_schema

#### serial_glob *= ''*

#### baudrate

#### reconnect_interval

#### max_queue

#### write_queue *: collections.deque[bytes]*

#### write_lock

#### push_json(data: collections.abc.Mapping[str, Any]) → None

Queue one packet to be written as a JSON line.

#### wait_ready(timeout: float = 15) → None

#### on_before_close() → None
