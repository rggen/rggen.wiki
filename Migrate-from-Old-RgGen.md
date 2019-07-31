# Migrate from Old RgGen

There are some differences between version 0.9 and the old version. This document will describe how to migrate from the old RgGen.

## Configuration File

### Renaming Attribute Names

Some attributes are renamed. You need to change attribute names according to the table below.

| Old Name                 | New Name               |
|:-------------------------|:-----------------------|
| data_width               | bus_width              |
| host_if                  | protocol               |
| unfold_sv_interface_port | fold_sv_interface_port |

### Changing Attribute Values

#### array_port_format

An allowed value name `vectored` is renamed.  New name is `serialized`.

#### unfold_sv_interface_port

According to renaming attribute name, polarity of this attribute is also swapped.

| Old Value    | New Value    |
|:-------------|:-------------|
| true/on/yes  | false/off/no |
| false/off/no | true/on/yes  |

## Register Map Document

### offset_address

Format of offset address is changed. For new format, you have to put a start address only; an end address is not needed.

* Old Format
    * `0x00 - 0x07`
* New Format
    * `0x00`

### array_size

The `array_size` attribute is renamed and its new name is `size`. It is to specify size of a register.
For the old format, `offset_address` is used to specify address range of register.
For current format, `size` is used to specify address range of a register instead.

If your offset_address description is used to show address range, you need to re-write like below:

* Old Format
    * offset_address: `0x00 - 0x07`
    * array_size: n/a
* New Format
    * offset_address: `0x00`
    * size: `[2]`

### bit_assignment

The `bit_assignment` attribute is enhanced and its format is also changed. A bit_assignment is described by `lsb` and `width` instead of `msb` and `lsb`.

* Old Format
    * `[0]`
    * `[3:0]`
* New Format
    * `0`
    * `0:4`

### Specifying Method of Bit Field

Condition for uniqueness of bit field name is relaxed; A bit field name should be unique within a register. To specify a bit field for some attribute, e.g. `reference` attribute, register name is also needed.

For example, `FOO_0` bit field belong to `FOO` register. To specify `FOO_0` bit field, you need to describe it like `FOO.FOO_0`.

### Order of Attributes

Order of attributes of register and bit field is changed according to the table below.

|   | Old Order      | New Order      |
|:--|:---------------|:---------------|
| 1 | offset address | register name  |
| 2 | register name  | offset address |
| 3 | array size     | size           |
| 4 | register type  | register type  |
| 5 | bit assignment | bit field name |
| 6 | bit field name | bit assignment |
| 7 | bit field type | bit field type |
| 8 | initial value  | initial value  |
| 9 | reference      | reference      |

* New Register Map Format

![new register map](https://github.com/rggen/rggen/wiki/images/spreadsheet.png)

* Old Register Map Format

![old register map](https://github.com/rggen/rggen/wiki/images/old_register_map.png)