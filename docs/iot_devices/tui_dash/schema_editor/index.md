# iot_devices.tui_dash.schema_editor

A lightweight JSON-schema based form editor.

This module provides the [`SchemaForm`](#iot_devices.tui_dash.schema_editor.SchemaForm) widget, a form editor driven
by a (subset of a) JSON schema.  It supports the basic scalar types,
enums, nested objects and arrays, and offers text suggestions for string
inputs from the schema's `examples` property.

The form mutates a deep copy of the data passed in, so callers can show
the form, validate the result against the schema, and only commit the new
data when the user saves.

## Attributes

| [`Path`](#iot_devices.tui_dash.schema_editor.Path)   | A path to a value in the form data.   |
|------------------------------------------------------|---------------------------------------|

## Classes

| [`CallbackButton`](#iot_devices.tui_dash.schema_editor.CallbackButton)   | A Button that runs a callback when pressed.                           |
|--------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`SchemaForm`](#iot_devices.tui_dash.schema_editor.SchemaForm)           | Holds a JSON schema and a mutable deep copy of the data being edited. |
| [`BaseEditor`](#iot_devices.tui_dash.schema_editor.BaseEditor)           | Base class for editors that are bound to a single path.               |
| [`StringEditor`](#iot_devices.tui_dash.schema_editor.StringEditor)       | Plain text input for strings.                                         |
| [`NumberEditor`](#iot_devices.tui_dash.schema_editor.NumberEditor)       | Text input for numbers.                                               |
| [`BooleanEditor`](#iot_devices.tui_dash.schema_editor.BooleanEditor)     | Switch for booleans.                                                  |
| [`EnumEditor`](#iot_devices.tui_dash.schema_editor.EnumEditor)           | Dropdown for enum values.                                             |
| [`SuggestInput`](#iot_devices.tui_dash.schema_editor.SuggestInput)       | A text input with a dropdown of suggestions.                          |
| [`SuggestEditor`](#iot_devices.tui_dash.schema_editor.SuggestEditor)     | String editor with suggestions from the schema examples property.     |
| [`ObjectEditor`](#iot_devices.tui_dash.schema_editor.ObjectEditor)       | Recursive editor for object schemas.                                  |
| [`ArrayEditor`](#iot_devices.tui_dash.schema_editor.ArrayEditor)         | Editor for arrays.                                                    |

## Functions

| [`make_editor`](#iot_devices.tui_dash.schema_editor.make_editor)(→ textual.widget.Widget)   | Create the right editor widget for a schema node.   |
|---------------------------------------------------------------------------------------------|-----------------------------------------------------|

## Module Contents

### iot_devices.tui_dash.schema_editor.Path

A path to a value in the form data.

Tuples are used rather than dotted strings so that config keys which
themselves contain dots stay unambiguous.

### *class* iot_devices.tui_dash.schema_editor.CallbackButton(label: Any, callback: collections.abc.Callable[[], collections.abc.Awaitable[None] | None], , classes: str | None = None)

Bases: `textual.widgets.Button`

A Button that runs a callback when pressed.

The callback is a closure created at compose time, so any per-button
data (keys, indices) is captured at creation rather than stored on
the button instance. This avoids the late-binding problem of loop
variables shared across buttons.

#### *async* on_button_pressed(event: textual.widgets.Button.Pressed) → None

### *class* iot_devices.tui_dash.schema_editor.SchemaForm(schema: dict[str, Any], data: dict[str, Any] | None = None, \*\*kwargs: Any)

Bases: `textual.widget.Widget`

Holds a JSON schema and a mutable deep copy of the data being edited.

All editors update `form.data` in place through this class, so after
the user is done, `form.data` contains the edited result. The
`dirty` flag reports whether anything was changed.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    SchemaForm {
        height: auto;
        layout: vertical;
    }
    """
```

</details>

#### schema

#### data *: dict[str, Any]*

#### dirty *= False*

#### compose() → textual.app.ComposeResult

#### get_value(path: Path) → Any

Get the value at path, or None if it does not exist.

#### set_value(path: Path, value: Any) → None

Set the value at path. A value of None deletes the key.

#### delete_value(path: Path) → None

Delete the key or list index at path.

#### append_value(path: Path, value: Any) → None

Append value to the list at path.

#### ensure_object(path: Path) → dict[str, Any]

Make sure a dict exists at path, creating one if needed.

#### ensure_array(path: Path) → list[Any]

Make sure a list exists at path, creating one if needed.

### *class* iot_devices.tui_dash.schema_editor.BaseEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any)

Bases: `textual.widget.Widget`

Base class for editors that are bound to a single path.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    BaseEditor {
        height: auto;
        width: 1fr;
    }
    """
```

</details>

#### form

#### path

#### schema

#### value

### *class* iot_devices.tui_dash.schema_editor.StringEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any)

Bases: [`BaseEditor`](#iot_devices.tui_dash.schema_editor.BaseEditor)

Plain text input for strings.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    StringEditor {
        height: auto;
        width: 1fr;
    }
    StringEditor Input {
        width: 1fr;
    }
    """
```

</details>

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash.schema_editor.NumberEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any)

Bases: [`BaseEditor`](#iot_devices.tui_dash.schema_editor.BaseEditor)

Text input for numbers.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    NumberEditor {
        height: auto;
        width: 1fr;
    }
    NumberEditor Input {
        width: 1fr;
    }
    """
```

</details>

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash.schema_editor.BooleanEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any)

Bases: [`BaseEditor`](#iot_devices.tui_dash.schema_editor.BaseEditor)

Switch for booleans.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    BooleanEditor {
        height: auto;
        width: 1fr;
    }
    """
```

</details>

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash.schema_editor.EnumEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any)

Bases: [`BaseEditor`](#iot_devices.tui_dash.schema_editor.BaseEditor)

Dropdown for enum values.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    EnumEditor {
        height: auto;
        width: 1fr;
    }
    """
```

</details>

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash.schema_editor.SuggestInput(editor: [BaseEditor](#iot_devices.tui_dash.schema_editor.BaseEditor))

Bases: `textual.widget.Widget`

A text input with a dropdown of suggestions.

Used to implement the schema `examples` property: as the user types,
matching examples are shown in a dropdown below the input.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    SuggestInput {
        height: auto;
        layout: vertical;
        width: 1fr;
    }
    SuggestInput Input {
        width: 1fr;
    }
    SuggestInput .suggest-list {
        display: none;
        position: absolute;
        offset-y: 3;
        width: 100%;
        height: auto;
        max-height: 6;
        layer: overlay;
        background: $surface;
        border: round $accent;
    }
    SuggestInput.open .suggest-list {
        display: block;
    }
    """
```

</details>

#### editor

#### examples

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash.schema_editor.SuggestEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any)

Bases: [`BaseEditor`](#iot_devices.tui_dash.schema_editor.BaseEditor)

String editor with suggestions from the schema examples property.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    SuggestEditor {
        height: auto;
        width: 1fr;
    }
    """
```

</details>

#### compose() → textual.app.ComposeResult

### *class* iot_devices.tui_dash.schema_editor.ObjectEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any = None)

Bases: `textual.widget.Widget`

Recursive editor for object schemas.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    ObjectEditor {
        height: auto;
        width: 1fr;
        layout: vertical;
    }
    ObjectEditor ObjectEditor,
    ObjectEditor ArrayEditor,
    ArrayEditor ObjectEditor,
    ArrayEditor ArrayEditor {
        margin-left: 2;
        padding-left: 1;
        border-left: heavy $accent;
    }
    ObjectEditor .prop-row {
        height: auto;
    }
    ObjectEditor .prop-label {
        width: auto;
        max-width: 30;
        padding-top: 1;
        margin-right: 1;
    }
    ObjectEditor .prop-readonly {
        width: 1fr;
        padding-top: 1;
        color: $text-muted;
    }
    ObjectEditor .container-label {
        width: 100%;
        padding-top: 1;
        text-style: bold;
    }
    ObjectEditor .remove-key {
        width: auto;
    }
    ObjectEditor .add-key-input {
        width: 1fr;
    }
    """
```

</details>

#### form

#### path

#### schema

#### compose() → textual.app.ComposeResult

#### *async* refresh_rows() → None

Rebuild the rows after a structural change.

### *class* iot_devices.tui_dash.schema_editor.ArrayEditor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any = None)

Bases: `textual.widget.Widget`

Editor for arrays.

#### DEFAULT_CSS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
    ArrayEditor {
        height: auto;
        width: 1fr;
        layout: vertical;
    }
    ArrayEditor .array-row {
        height: auto;
    }
    ArrayEditor .array-remove,
    ArrayEditor .array-add {
        width: auto;
    }
    """
```

</details>

#### form

#### path

#### schema

#### compose() → textual.app.ComposeResult

#### *async* refresh_rows() → None

### iot_devices.tui_dash.schema_editor.make_editor(form: [SchemaForm](#iot_devices.tui_dash.schema_editor.SchemaForm), path: Path, schema: dict[str, Any], value: Any) → textual.widget.Widget

Create the right editor widget for a schema node.
