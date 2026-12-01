# iot_devices.devices.GPIODevice.backend

Pin name resolution, chip discovery and safety checks on top of gpiod.

Accepted pin specs:

* `MOCK1`            – offset 1 on the built-in mock chip (no hardware).
* `17` or `BCM17`  – offset 17 on the first `/dev/gpiochip*` that
  exposes a line there.  This keeps old configs working.
* `gpiochip0:17`     – offset 17 on `gpiochip0`.
* `gpiochip0:BTN1`   – the line named `BTN1` on `gpiochip0`.

[`resolve_name()`](#iot_devices.devices.GPIODevice.backend.resolve_name) finds the matching line, while
[`list_available_pins()`](#iot_devices.devices.GPIODevice.backend.list_available_pins) enumerates what is present on the system.

## Attributes

| [`CONSUMER_NAME`](#iot_devices.devices.GPIODevice.backend.CONSUMER_NAME)         | Consumer string reported to the kernel for our requests.                |
|----------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [`BLOCKED_CONSUMERS`](#iot_devices.devices.GPIODevice.backend.BLOCKED_CONSUMERS) | Consumers (matched case-insensitively, by substring) we refuse to poke. |
| [`GPIOCHIP_GLOB`](#iot_devices.devices.GPIODevice.backend.GPIOCHIP_GLOB)         | Glob matching GPIO chip character devices.                              |
| [`MOCK_PREFIX`](#iot_devices.devices.GPIODevice.backend.MOCK_PREFIX)             | Prefix identifying a mock pin, e.g. `MOCK1`.                            |

## Classes

| [`ResolvedLine`](#iot_devices.devices.GPIODevice.backend.ResolvedLine)   | A concrete GPIO line: a chip plus an offset within it.   |
|--------------------------------------------------------------------------|----------------------------------------------------------|

## Functions

| [`parse_offset`](#iot_devices.devices.GPIODevice.backend.parse_offset)(→ int)                                             | Parse a legacy pin spec: a plain number or `BCMx`.                                                            |
|---------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [`normalize_chip_path`](#iot_devices.devices.GPIODevice.backend.normalize_chip_path)(→ str)                               | Normalize a chip reference to an absolute device path.                                                        |
| [`open_chip`](#iot_devices.devices.GPIODevice.backend.open_chip)(chip_path)                                               | Open a chip, dispatching mock paths to the mock backend.                                                      |
| [`real_chip_paths`](#iot_devices.devices.GPIODevice.backend.real_chip_paths)(→ list[str])                                 | Return the paths of GPIO chips present on the system, sorted.                                                 |
| [`iter_lines`](#iot_devices.devices.GPIODevice.backend.iter_lines)(→ collections.abc.Iterator[ResolvedLine])              | Yield a [`ResolvedLine`](#iot_devices.devices.GPIODevice.backend.ResolvedLine) for every line on `chip_path`. |
| [`list_available_pins`](#iot_devices.devices.GPIODevice.backend.list_available_pins)(→ list[ResolvedLine])                | List every GPIO line available for use.                                                                       |
| [`pin_spec_for`](#iot_devices.devices.GPIODevice.backend.pin_spec_for)(→ str)                                             | Return the canonical pin spec for a resolved line.                                                            |
| [`describe_line`](#iot_devices.devices.GPIODevice.backend.describe_line)(→ str)                                           | Human readable description, stored in device metadata.                                                        |
| [`consumer_is_blocked`](#iot_devices.devices.GPIODevice.backend.consumer_is_blocked)(→ bool)                              | True if a line's consumer is on the do-not-touch blacklist.                                                   |
| [`resolve_name`](#iot_devices.devices.GPIODevice.backend.resolve_name)(→ ResolvedLine)                                    | Resolve a pin spec into a concrete [`ResolvedLine`](#iot_devices.devices.GPIODevice.backend.ResolvedLine).    |
| [`check_line_is_safe`](#iot_devices.devices.GPIODevice.backend.check_line_is_safe)(→ None)                                | Refuse to touch a line claimed by a blacklisted consumer.                                                     |
| [`open_output_line`](#iot_devices.devices.GPIODevice.backend.open_output_line)(line, \*, active_low, initial_active)      | Request an exclusive output line, checking safety first.                                                      |
| [`open_input_line`](#iot_devices.devices.GPIODevice.backend.open_input_line)(line, \*, active_low, bias, debounce_period) | Request an exclusive input line with edge detection.                                                          |

## Module Contents

### iot_devices.devices.GPIODevice.backend.CONSUMER_NAME *= 'iot_devices'*

Consumer string reported to the kernel for our requests.

### iot_devices.devices.GPIODevice.backend.BLOCKED_CONSUMERS *= ('kernel',)*

Consumers (matched case-insensitively, by substring) we refuse to poke.

### iot_devices.devices.GPIODevice.backend.GPIOCHIP_GLOB *= '/dev/gpiochip\*'*

Glob matching GPIO chip character devices.

### iot_devices.devices.GPIODevice.backend.MOCK_PREFIX *= 'mock'*

Prefix identifying a mock pin, e.g. `MOCK1`.

### *class* iot_devices.devices.GPIODevice.backend.ResolvedLine

A concrete GPIO line: a chip plus an offset within it.

#### chip_path *: str*

#### offset *: int*

#### line_name *: str*

#### chip_label *: str*

#### mock *: bool*

#### used *: bool*

#### consumer *: str*

### iot_devices.devices.GPIODevice.backend.parse_offset(spec: str) → int

Parse a legacy pin spec: a plain number or `BCMx`.

Raises:
: ValueError: if the spec is neither.

### iot_devices.devices.GPIODevice.backend.normalize_chip_path(part: str) → str

Normalize a chip reference to an absolute device path.

Accepts `0`, `gpiochip0` or `/dev/gpiochip0`.

### iot_devices.devices.GPIODevice.backend.open_chip(chip_path: str)

Open a chip, dispatching mock paths to the mock backend.

### iot_devices.devices.GPIODevice.backend.real_chip_paths() → list[str]

Return the paths of GPIO chips present on the system, sorted.

### iot_devices.devices.GPIODevice.backend.iter_lines(chip_path: str) → collections.abc.Iterator[[ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine)]

Yield a [`ResolvedLine`](#iot_devices.devices.GPIODevice.backend.ResolvedLine) for every line on `chip_path`.

### iot_devices.devices.GPIODevice.backend.list_available_pins(include_mock: bool = True) → list[[ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine)]

List every GPIO line available for use.

Args:
: include_mock: also include the built-in mock chip's lines.

### iot_devices.devices.GPIODevice.backend.pin_spec_for(line: [ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine)) → str

Return the canonical pin spec for a resolved line.

### iot_devices.devices.GPIODevice.backend.describe_line(line: [ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine)) → str

Human readable description, stored in device metadata.

### iot_devices.devices.GPIODevice.backend.consumer_is_blocked(consumer: str) → bool

True if a line's consumer is on the do-not-touch blacklist.

### iot_devices.devices.GPIODevice.backend.resolve_name(spec: str) → [ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine)

Resolve a pin spec into a concrete [`ResolvedLine`](#iot_devices.devices.GPIODevice.backend.ResolvedLine).

Raises:
: ValueError: if the spec is malformed or matches nothing.

### iot_devices.devices.GPIODevice.backend.check_line_is_safe(line: [ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine)) → None

Refuse to touch a line claimed by a blacklisted consumer.

Raises:
: ValueError: if the line is in use by a blacklisted consumer.

### iot_devices.devices.GPIODevice.backend.open_output_line(line: [ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine), , active_low: bool, initial_active: bool, consumer: str = CONSUMER_NAME)

Request an exclusive output line, checking safety first.

### iot_devices.devices.GPIODevice.backend.open_input_line(line: [ResolvedLine](#iot_devices.devices.GPIODevice.backend.ResolvedLine), , active_low: bool, bias: gpiod.line.Bias, debounce_period: datetime.timedelta, consumer: str = CONSUMER_NAME)

Request an exclusive input line with edge detection.
