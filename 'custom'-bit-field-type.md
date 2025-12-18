# `custom` bit field type

This bit field type allows you to define a bit field not supported by the predefined bit field types. You can construct your own bit field by setting properties described below.

## Notation

For Ruby, JSON, TOML and YAML formats, an array notation is used to describe this bit field type. The first element is type name: `custom`. The second element is a map object including property specifications. Followings are examples.

* Ruby

```ruby
type [:custom, sw_write: :set_1, sw_read: :clear]
```

* JSON

```json
"type": ["custom", {"sw_write": "set_1", "sw_read": "clear"}]
```

* TOML

```toml
type = ['custom', { sw_write = 'set_1', sw_read = 'clear' }]
```

* YAML

```yaml
type: [custom, sw_write: set_1, sw_read: clear]
```

For spreadsheet formats, type name and property specifications are separated by a colon `:`character. Each property specifications are separated by a newline `\n` or comma `,` characters. In addition, a property specification is devided into property name and its value. These are separated by a colon `:` character. That is:

```
custom:
sw_write set_1
sw_read: clear
```

## Properties

You can specify properties described in this section to construct your own bit field.

* `sw_read`
    * Specify the action on SW read
    * Allowed values
        * `none`
            * no read data is returned
        * `default`
            * return the current value
        * `clear`
           * return the current value and clear all bits of the bit field to 0
        * `set`
            * return the current value and set all bits of the bit field to 1
* `sw_write`
    * Specify the action on SW write
    * Allowed value
        * `none`
            * no data is written to the bit field
        * `default`
            * write the given data to the bit field as-is
        * `clear`
            * clear all bits of the bit field to 0
        * `clear_0`
            * clear bits matched with the write bits of which value is 0
        * `clear_1`
            * clear bits matched with the write bits of which value is 1
        * `set`
            * set all bits of the bit field to 1
        * `set_0`
            * set bits matched with the write bits of which value is 0
        * `set_1`
            * set bits matched with the write bits of which value is 1
        * `toggle_0`
            * toggle bits matched with the write bits of which value is 0
        * `toggle_1`
            * toggle bits matched with the write bits of which value is 1
* `sw_write_once`
    * Specify whether or not the bit field is a write-once field
    * Allowed value
        * true/on/yes
        * false/off/no
* `hw_write`
    * Specify whether or not its hw write port is used
    * Allowed value
        * true/on/yes
        * false/off/no
* `hw_set`
    * Specify whether or not its hw set port is used
    * Allowed value
        * true/on/yes
        * false/off/no
* `hw_clear`
    * Specify whether or not its hw clear port is used
    * Allowed value
        * true/on/yes
        * false/off/no
* `read_trigger`
    * Specify whether or not its read trigger port is used
    * Allowed value
        * true/on/yes
        * false/off/no
* `write_trigger`
    * Specify whether or not its write trigger port is used
    * Allowed value
        * true/on/yes
        * false/off/no