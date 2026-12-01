# iot_devices.devices.JsonLines.udp

JSON lines device that talks over UDP.

Unicast, broadcast and multicast peers are all supported.  The remote
address is periodically re-resolved, and when it is an mDNS `.local`
name the socket is rebuilt every few minutes, because the socket can end
up bound to a stale interface after the network disconnects and
reconnects.

Incoming packets are dropped unless their source or destination IP
matches the latest remote address.  The destination check lets several
devices share one multicast group without acting on each other's
traffic.

## Attributes

| [`logger`](#iot_devices.devices.JsonLines.udp.logger)                     |    |
|---------------------------------------------------------------------------|----|
| [`LOCAL_SUFFIX`](#iot_devices.devices.JsonLines.udp.LOCAL_SUFFIX)         |    |
| [`MAX_PACKET_BYTES`](#iot_devices.devices.JsonLines.udp.MAX_PACKET_BYTES) |    |
| [`RECV_TIMEOUT`](#iot_devices.devices.JsonLines.udp.RECV_TIMEOUT)         |    |

## Classes

| [`UDPJsonLines`](#iot_devices.devices.JsonLines.udp.UDPJsonLines)   | Exchange JSON lines with a UDP peer, or via multicast.   |
|---------------------------------------------------------------------|----------------------------------------------------------|

## Functions

| [`parse_address`](#iot_devices.devices.JsonLines.udp.parse_address)(→ tuple[str, int])   | Split a `host:port` string, allowing a blank host.       |
|------------------------------------------------------------------------------------------|----------------------------------------------------------|
| [`is_multicast`](#iot_devices.devices.JsonLines.udp.is_multicast)(→ bool)                | Return True if host is a numeric IPv4 multicast address. |

## Module Contents

### iot_devices.devices.JsonLines.udp.logger

### iot_devices.devices.JsonLines.udp.LOCAL_SUFFIX *= '.local'*

### iot_devices.devices.JsonLines.udp.MAX_PACKET_BYTES *= 65536*

### iot_devices.devices.JsonLines.udp.RECV_TIMEOUT *= 0.5*

### iot_devices.devices.JsonLines.udp.parse_address(value: str) → tuple[str, int]

Split a `host:port` string, allowing a blank host.

### iot_devices.devices.JsonLines.udp.is_multicast(host: str) → bool

Return True if host is a numeric IPv4 multicast address.

### *class* iot_devices.devices.JsonLines.udp.UDPJsonLines(config: dict[str, Any], \*\*kw: Any)

Bases: [`iot_devices.devices.JsonLines.JsonLinesDevice`](../index.md#iot_devices.devices.JsonLines.JsonLinesDevice)

Exchange JSON lines with a UDP peer, or via multicast.

The JSON Lines family allows you to communicate over various transports
using lines of JSON.

Each entry in the `keys` config maps a remote JSON key name to a
local datapoint.

Keys marked `output` become writable datapoints
whose values are pushed to the peer; all other keys are read only and
are only ever written by incoming packets.

#### device_type *= 'UDPJsonLines'*

#### config_schema

#### interface *= ''*

#### resolve_interval

#### local_refresh_interval

#### reconnect_interval

#### sock_lock

#### sock *: socket.socket | None* *= None*

#### remote_ip *: str | None* *= None*

#### remote_is_multicast

#### remote_sockaddr *: tuple[str, int] | None* *= None*

#### push_json(data: collections.abc.Mapping[str, Any]) → None

Send one packet to the peer, if the socket is ready.

#### wait_ready(timeout: float = 15) → None

#### on_before_close() → None
