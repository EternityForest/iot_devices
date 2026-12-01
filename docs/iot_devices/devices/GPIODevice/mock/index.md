# iot_devices.devices.GPIODevice.mock

A minimal in-process mock of the libgpiod v2 Python API.

The real `gpiod` bindings talk to the kernel over a character device,
which is unavailable (and undesirable) in tests and on machines without GPIO
hardware.  This module re-implements just the small subset of the API that
the GPIO devices rely on.  Pins named like `MOCK1` are served by a mock
chip whose state is shared process-wide, keyed by chip path, so that mock
pins behave like real ones.

The helpers at the bottom of the module let a test inspect or drive a mock
line directly, and simulate a line that is already claimed by a foreign
consumer such as the kernel.

## Attributes

| [`MOCK_CHIP_PATH`](#iot_devices.devices.GPIODevice.mock.MOCK_CHIP_PATH)       | Chip path used by pins named like `MOCK1`.            |
|-------------------------------------------------------------------------------|-------------------------------------------------------|
| [`DEFAULT_NUM_LINES`](#iot_devices.devices.GPIODevice.mock.DEFAULT_NUM_LINES) | Number of lines exposed by an auto-created mock chip. |

## Classes

| [`MockLine`](#iot_devices.devices.GPIODevice.mock.MockLine)               | Mutable state for a single mock line.                      |
|---------------------------------------------------------------------------|------------------------------------------------------------|
| [`MockChipInfo`](#iot_devices.devices.GPIODevice.mock.MockChipInfo)       |                                                            |
| [`MockLineInfo`](#iot_devices.devices.GPIODevice.mock.MockLineInfo)       |                                                            |
| [`MockEdgeEvent`](#iot_devices.devices.GPIODevice.mock.MockEdgeEvent)     |                                                            |
| [`MockChipState`](#iot_devices.devices.GPIODevice.mock.MockChipState)     | Shared state for one mock chip, keyed by path in `_chips`. |
| [`MockChip`](#iot_devices.devices.GPIODevice.mock.MockChip)               | Mock stand-in for `gpiod.Chip`.                            |
| [`MockLineRequest`](#iot_devices.devices.GPIODevice.mock.MockLineRequest) | Mock stand-in for `gpiod.LineRequest`.                     |

## Functions

| [`request_lines`](#iot_devices.devices.GPIODevice.mock.request_lines)(→ MockLineRequest)   | Mock equivalent of `gpiod.request_lines()`.                  |
|--------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| [`is_mock_chip`](#iot_devices.devices.GPIODevice.mock.is_mock_chip)(→ bool)                | True if `path` should be served by the mock backend.         |
| [`register_chip`](#iot_devices.devices.GPIODevice.mock.register_chip)(→ None)              | Create (or replace) a mock chip at an arbitrary path.        |
| [`get_line_state`](#iot_devices.devices.GPIODevice.mock.get_line_state)(→ MockLine)        | Return the mutable mock line, mainly for test assertions.    |
| [`drive_line`](#iot_devices.devices.GPIODevice.mock.drive_line)(→ None)                    | Externally drive a mock line's electrical level.             |
| [`set_line_consumer`](#iot_devices.devices.GPIODevice.mock.set_line_consumer)(→ None)      | Pretend a line is already claimed by some other consumer.    |
| [`reset`](#iot_devices.devices.GPIODevice.mock.reset)(→ None)                              | Drop all mock chip state.  Call between tests for isolation. |

## Module Contents

### iot_devices.devices.GPIODevice.mock.MOCK_CHIP_PATH *= 'mock'*

Chip path used by pins named like `MOCK1`.

### iot_devices.devices.GPIODevice.mock.DEFAULT_NUM_LINES *= 64*

Number of lines exposed by an auto-created mock chip.

### *class* iot_devices.devices.GPIODevice.mock.MockLine

Mutable state for a single mock line.

`physical` is the electrical level, while [`logical_value()`](#iot_devices.devices.GPIODevice.mock.MockLine.logical_value)
applies the `active_low` inversion the way libgpiod does.

#### offset *: int*

#### name *: str*

#### used *: bool* *= False*

#### consumer *: str* *= ''*

#### direction *: gpiod.line.Direction*

#### active_low *: bool* *= False*

#### bias *: gpiod.line.Bias*

#### debounce_period *: datetime.timedelta*

#### physical *: bool* *= False*

#### logical_value() → gpiod.line.Value

#### apply_settings(settings: gpiod.line_settings.LineSettings) → None

Apply a request's line settings, seeding physical state.

#### reset() → None

Return the line to its idle, unrequested state.

### *class* iot_devices.devices.GPIODevice.mock.MockChipInfo

#### name *: str*

#### label *: str*

#### num_lines *: int*

### *class* iot_devices.devices.GPIODevice.mock.MockLineInfo

#### offset *: int*

#### name *: str*

#### used *: bool*

#### consumer *: str*

#### direction *: gpiod.line.Direction*

#### active_low *: bool*

#### bias *: gpiod.line.Bias*

#### edge_detection *: gpiod.line.Edge*

#### debounce_period *: datetime.timedelta*

### *class* iot_devices.devices.GPIODevice.mock.MockEdgeEvent

#### event_type *: gpiod.edge_event.EdgeEvent.Type*

#### line_offset *: int*

#### timestamp_ns *: int*

### *class* iot_devices.devices.GPIODevice.mock.MockChipState

Shared state for one mock chip, keyed by path in `_chips`.

#### path *: str*

#### label *: str*

#### lines *: dict[int, [MockLine](#iot_devices.devices.GPIODevice.mock.MockLine)]*

#### condition *: threading.Condition*

#### events *: list[tuple[int, gpiod.edge_event.EdgeEvent.Type]]* *= []*

### *class* iot_devices.devices.GPIODevice.mock.MockChip(path: str)

Mock stand-in for `gpiod.Chip`.

#### \_\_enter_\_() → [MockChip](#iot_devices.devices.GPIODevice.mock.MockChip)

#### \_\_exit_\_(\*args: object) → None

#### close() → None

#### *property* path *: str*

#### get_info() → [MockChipInfo](#iot_devices.devices.GPIODevice.mock.MockChipInfo)

#### line_offset_from_id(id: str | int) → int

#### get_line_info(line: str | int) → [MockLineInfo](#iot_devices.devices.GPIODevice.mock.MockLineInfo)

#### request_lines(config: dict[int | str, gpiod.line_settings.LineSettings | None], consumer: str | None = None, event_buffer_size: int | None = None, output_values: dict[int | str, gpiod.line.Value] | None = None) → [MockLineRequest](#iot_devices.devices.GPIODevice.mock.MockLineRequest)

### *class* iot_devices.devices.GPIODevice.mock.MockLineRequest(state: [MockChipState](#iot_devices.devices.GPIODevice.mock.MockChipState), offsets: list[int], consumer: str | None)

Mock stand-in for `gpiod.LineRequest`.

#### \_\_bool_\_() → bool

#### *property* offsets *: list[int]*

#### *property* num_lines *: int*

#### *property* chip_name *: str*

#### set_value(line: int | str, value: gpiod.line.Value) → None

#### set_values(values: dict[int | str, gpiod.line.Value]) → None

#### get_value(line: int | str) → gpiod.line.Value

#### get_values(lines: list[int | str] | None = None) → list[gpiod.line.Value]

#### wait_edge_events(timeout: float | None = None) → bool

#### read_edge_events(max_events: int | None = None) → list[[MockEdgeEvent](#iot_devices.devices.GPIODevice.mock.MockEdgeEvent)]

#### release() → None

### iot_devices.devices.GPIODevice.mock.request_lines(path: str, config: dict[int | str, gpiod.line_settings.LineSettings | None], consumer: str | None = None, event_buffer_size: int | None = None, output_values: dict[int | str, gpiod.line.Value] | None = None) → [MockLineRequest](#iot_devices.devices.GPIODevice.mock.MockLineRequest)

Mock equivalent of `gpiod.request_lines()`.

### iot_devices.devices.GPIODevice.mock.is_mock_chip(path: str) → bool

True if `path` should be served by the mock backend.

### iot_devices.devices.GPIODevice.mock.register_chip(path: str, , num_lines: int = DEFAULT_NUM_LINES, label: str = 'mock', line_names: dict[int, str] | None = None) → None

Create (or replace) a mock chip at an arbitrary path.

Used by tests to stand in for a real `/dev/gpiochipX` device.

### iot_devices.devices.GPIODevice.mock.get_line_state(chip_path: str, offset: int) → [MockLine](#iot_devices.devices.GPIODevice.mock.MockLine)

Return the mutable mock line, mainly for test assertions.

### iot_devices.devices.GPIODevice.mock.drive_line(chip_path: str, offset: int, physical: bool) → None

Externally drive a mock line's electrical level.

This stands in for a button or sensor attached to an input pin.

### iot_devices.devices.GPIODevice.mock.set_line_consumer(chip_path: str, offset: int, consumer: str) → None

Pretend a line is already claimed by some other consumer.

### iot_devices.devices.GPIODevice.mock.reset() → None

Drop all mock chip state.  Call between tests for isolation.
