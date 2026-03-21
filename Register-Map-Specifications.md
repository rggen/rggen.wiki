# Register Map Specifications

This document will describe basic structure of register map specifications and allowed attributes.

## Basic Structure

The register map specification consists of following 4 structures:

* **register block**
    * Represents a design hierarchy
    * Can contain one or more register files and registers
* **register file**
    * A logical collection of register files and registers
    * Can contain one or more register files and registers
* **register**
    * A set of one or more bit fields
    * A single entry that is accessible by software at a given address
* **bit field**
    * The lowest-level structure
    * Provides basic functionalities of CSRs

You can write your register map specification by using following file formats:

* Ruby with description APIs
* YAML/JSON/TOML
* Spreadsheet

### Ruby

There are 4 basic APIs to describe your register map specifications:

* `register_block`
    * Describe attributes of a register block in the given block
    * Describe followed register files by using the `register_file` API
    * Describe followed registers by using the `register` API
* `register_file`
    * Describe attributes of a register file in the given block
    * Describe followed register files by using the `register_file` API
    * Describe followed registers by using the `register` API
* `register`
    * Describe attributes of a register in the given block
    * Describe followed bit fields by using the `bit_field` API
* `bit_field`
    * Describe attributes of a bit field in the given block

You can use these APIs to write your register map specifications like below:

```ruby
register_block {
  # Describe attributes of a register block here
  # E.G. block name, size
  name 'block_0'
  byte_size 256

  register {
    # Describe attributes of a register here
    # E.G. register name, offset address
    name 'register_0'
    offset_address 0x00

    bit_field {
      # Describe attributes of a bit field here
      # E.G. bit field name, bit assignment
      name 'bit_field_0'
      bit_assignment lsb: 0
    }

    bit_field {
      name 'bit_field_1'
      bit_assignment lsb: 8, width: 2
    }
  }

  register_file {
    # Describe attributes of a register file here
    # E.G. name, offset address
    name 'register_file_0'
    offset_address 0x10

    register {
      name 'register_file_1'
      offset_address 0x00

      bit_field {
        name 'bit_field_2'
        bit_assignment lsb: 0
      }

      bit_field {
        name 'bit_field_3'
        bit_assignment lsb: 8, width: 2
      }
    }
  }
}
```

In addition, there are APIs to describe for each attributes. Details will be describe in following sections.

You can get detailed samples from [here](https://github.com/rggen/rggen-sample/blob/master/block_0.rb)
and [here](https://github.com/rggen/rggen-sample/blob/master/block_1.rb)

### YAML/JSON/TOML

A register map structure is described by using an array of associative array. Attributes are described as member of an associative array.
In addition, there are 8 special members listed below:

| Key Name                            | Note                           |
|:------------------------------------|:-------------------------------|
| `register_block`, `register_blocks` | Describe register block layers |
| `register_file`, `register_files`   | Describe register file layers  |
| `register`, `registers`             | Describe register layers       |
| `bit_field`, `bit_fields`           | Describe bit field layers      |

These are used to describe lower layer structures.
Members named `register_block`, `register_file`, `register` and `bit_field` can hold one structure and
members named `register_blocks`, `register_files`, `registers` and `bit_fields` can hold multiple structures by using the array notation.

These are simple samples by using YAML format.

```yaml
- register_block:
  - name: block_0
    byte_size: 256
    bus_width: 32
    protocol: apb

  - register:
    - name: register_0
      offset_address: 0x00
      bit_fields:
      - { name: bit_field_0, bit_assignment: { lsb: 0           } }
      - { name: bit_field_1, bit_assignment: { lsb: 8, width: 2 } }

  - register_file:
    - name: register_file_0
      offset_address: 0x10

    - register:
      - name: register_1
        offset_address: 0x00
        bit_fields:
        - { name: bit_field_2, bit_assignment: { lsb: 0           } }
        - { name: bit_field_3, bit_assignment: { lsb: 8, width: 2 } }
```

```yaml
register_blocks:
  - name: block_0
    byte_size: 256
    bus_width: 32
    protocol: apb

    registers:
      - name: register_0
        offset_address: 0x00
        bit_fields:
          - { name: bit_field_0, bit_assignment: { lsb: 0           } }
          - { name: bit_field_1, bit_assignment: { lsb: 8, width: 2 } }

    register_files:
      - name: register_file_0
        offset_address: 0x10

        registers:
          - name: register_1
            offset_address: 0x00
              - { name: bit_field_2, bit_assignment: { lsb: 0           } }
              - { name: bit_field_3, bit_assignment: { lsb: 8, width: 2 } }
```

You can get detailed samples from [here](https://github.com/rggen/rggen-sample/blob/master/block_0.yml)
and [here](https://github.com/rggen/rggen-sample/blob/master/block_1.yml).

### Spreadsheet

Following spreadsheet formats are supported:

* XLSX
* ODS
* CSV

Description rules for spreadsheet format are listed below.

* Describe a register block by using one sheet
* Put attributes of a register block to cells from 1st to 4th of 3rd column.
* Start description of registers from 7th row
* Put attributes of registers to cells from 2nd to 5th
* Start description of bit fields from 6th column

![spreadsheet](https://github.com/rggen/rggen/wiki/images/spreadsheet.png)

You can get an sample XLSX file from [here](https://github.com/rggen/rggen-sample/blob/master/block_0.xlsx).

#### Note

Spreadsheet format does not support the `register_file` layer.

## Allowed Attributes

This section will describe allowed attributes. In this section, `(m, n)` means that cell located where mth row and nth column are crossed.

### Attributes of Register Block

#### name

This is specify name of a register block. It should be unique within a register map.

* API/Key name
    * `name`
* Cell location
    * (1, 3)
* Optional
    * No

#### byte_size

This is to specify byte size of a register block.

* API/Key name
    * `byte_size`
* Cell location
    * (2, 3)
* Optional
    * No

#### bus_width

This is to specify data bus width of a register block.
Bus width specified in the configuration file will be used if it is not specified.

* API/Key name
    * `bus_width`
* Cell location
    * (3, 3)
* Optional
    * Yes

#### protocol

This is to specify bus protocol of a register block.
Protocol specified in the configuration file will be used if it is not specified.

* API/Key name
    * `protorol`
* Cell location
    * (4, 3)
* Optional
    * Yes

#### comment

This is for comments for a register block.

* API/Key name
    * `comment`
* Cell location
    * N/A
* Optional
    * Yes

### Attributes of Register File

#### name

This is to specify name of a register file. It should be unique within the parent register block/register file.

* API/Key name
    * `name`
* Cell location
    * N/A
* Optional
    * No

#### offset_address

This is to specify offset address of a register file.

* API/Key name
    * `offset_address`
* Cell location
    * N/A
* Optional
    * Yes

Offset address will be calculated from the previous register file/register.
Address range of a register file cannot be shared with other register files and registers.

#### size

This is to specify repeatation size of a register file.

* API/Key name
    * `size`
* Value format
    * integer (single dimension)
    * array of integer (multiple dimensions)
* Cell location
    * N/A
* Optional
    * Yes

You can specify the optional field `step` to specify gap between two array register file elements in `byte` unit.

For Ruby, YAML, JSON and TOML formats, an associative array is used to specify the `step` value. That is:

* Ruby

```ruby
size: [4, step: 8]
```

* YAML

```yaml
size: [4, step: 8]
```

* JSON

```json
"size": [ 4, { "step": 8 }]
```

* TOML

```toml
size = [4, { step = 8 }]
```

For spreadsheet format, the repeatation size and the step value are separated by a colon `:` character and the step value is headed by `step:` keyword. That is:

```
4: step: 8
```

#### comment

This is for comments for a register file.

* API/Key name
    * `comment`
* Cell location
    * N/A
* Optional
    * Yes

### Attributes of Register

#### name

This is to specify name of a register. It should be unique within the parent register block/register file.

* API/Key name
    * `name`
* Cell location
    * (5 + n, 2)
* Optional
    * No

#### offset_address

This is to specify offset address of a register.

* API/Key name
    * `offset_address`
* Cell location
    * (5 + n, 3)
* Optional
    * Yes

Two registers can share the same address range if access policies of these registers are different. That is:

| Access Policy 1 | Access Policy 2 | Share Address Range? |
|:----------------|:----------------|:---------------------|
| read-write      | read-write      | No                   |
| read-write      | read only       | No                   |
| read-write      | write-only      | No                   |
| read-only       | read-only       | No                   |
| write-only      | write-only      | No                   |
| reserved        | any             | No                   |
| any             | reserved        | No                   |
| read-only       | write-only      | Yes                  |

Offset address will be calculated from the previous register if it is not specified.

#### size

For `default` and `indirect` register type, this is to specify repetition size of a register.
For `external` register type, this is to specify how many words a register contains.

* API/Key name
    * `size`
* Value format
    * integer (single dimension)
    * array of integer (multiple dimensions)
* Cell location
    * (5 + n, 4)
* Optional
    * Yes

You can specify the optional field `step` to specify gap between two array register elements in `byte` unit.

See [Register File#size](#size) for the notation of this field.

#### type

This is to specify type of a register.

* API/Key name
    * `type`
* Cell location
    * (5 + n, 5)
* Allowed register types
    * rw
    * external
    * indirect
    * reserved
    * maskable
* Optional
    * Yes


##### default

This type is selected when the `type` field is not specified.

##### rw

This type is similar to the `default` register type but its accessibility is `read-write` regardless of accessiblity of bit fields contained.

##### external

This register type is to connect the address range of a register with an external module, e.g. SRAM, FIFO, other CSR module. Generated CSR modules will have interface (rggen_bus_if) port(s) named *`register_name`_bus_if*.

Protocol of the access interface is described [[here|Specification for RgGen Bus Interface Protocol]].

##### indirect

This register type is used to assign some registers to the same address range. These registers are distinguished by using *index bit fields* and you need to specify them.

There are two types of index bit field. One is *array index bit field* used as index of an array register. Another one is *value index bit field* used as an enable condition.

For Ruby, YAML JSON and TOML formats, an array notation is used for the description. First element is name of register name: `indirect`. Rest elements are specifications of index bit fields. For array index bit fields, you only have to put name of an index bit field. For value index bit fields, you need to pack name of an index bit field and its value to an array. You can also use an assoiative array to specify multiple value index fields. That is:

* Ruby

```ruby
type [:indirect, 'foo.foo_0', 'bar.bar_0', ['baz.baz_0', 0], ['baz.baz_1', 1]]
type [:indirect, 'foo.foo_0', 'bar.bar_0', { 'baz.baz_0' => 0, 'baz.baz_1' => 1 }]
```

* YAML

```yaml
type: [indirect, foo.foo_0, bar.bar_0, [baz.baz_0, 0], [baz.baz_1, 1]]
type: [indirect, foo.foo_0, bar.bar_0, baz.baz_0: 0, baz.baz_1: 1]
```

* JSON

```json
"type": ["indirect", "foo.foo_0", "bar.bar_0", ["baz.baz_0", 0], ["baz.baz_1", 1]]
"type": ["indirect", "foo.foo_0", "bar.bar_0", {"baz.baz_0": 0, "baz.baz_1": 1}]
```

* TOML

```toml
type = ['indirect', 'foo.foo_0', 'bar.bar_0', ['baz.baz_0', 0], ['baz.baz_1', 1]]
type = ['indirect', 'foo.foo_0', 'bar.bar_0', {'baz.baz_0' = 0, 'baz.baz_1' = 1}]
```

For spreadsheet format, type name and specifications of index fields are separated by a colon `:` character. Each specifications of index bit fields are separated by a newline `\n` or comma `,` characters. In addition, for value index bit fields, name of index bit field and its value are separated by a colon `:` character. That is:

```
indirect:
foo.foo_0
bar.bar_0
baz.baz_0:0
baz.baz_1:1
```

Followings are examples to show usage of index bit fields.

* FOO register
    * size: [2, 3]
    * array index bit fields
        * BAR.BAR_0 bit field
        * BAZ.BAZ_0 bit field

This example shows usage of array index bit fields.

BAR.BAR_0 and BAZ.BAZ_0 bit fields are used as index of FOO register. FOO[0][1] can be accessed only when BAR.BAR_0 bit field is 0 and BAZ.BAZ_0 bit field is 1.

* FOO_0 register
    * value index bit field
        * BAR.BAR_0 bit field, value 0
* FOO_1 register
    * value index bit field
        * BAR.BAR_0 bit field, value 1

This example shows usage of value index bit fields.

BAR.BAR_0 bit field is used to determine which register is enabled. If BAR.BAR_0 bit field is 0 then FOO_0 register can be accessed. If BAR.BAR_0 bit field is 1 then FOO_1 register can be accessed.

* FOO register
    * size: [2, 3]
    * array index bit fields
        * BAR.BAR_0 bit field
        * BAR.BAR_1 bit field
    * value index bit field
        * BAZ.BAZ_0 bit field, value 0

This example shows combination of both types of index bit fields. If BAZ.BAZ_0 bit field is not 0 then all elements of FOO register cannot be accessed. If BAR.BAR_0 bit field is 0, BAR.BAR_1 bit field is 1 and BAZ.BAZ_0 bit field is 0 then FOO[0][1] register can be accessed.

##### reserved

This register type is used to reserve the address range for future use.

##### maskable

This register type supports write masking.
The write mask is embedded in the upper half word of the write data.
Bit fields must be assigned only to the lower half word of the bus width.

For example, with BUS_WIDTH=32:
* Bits [31:16]: mask bits — bit N=1 enables write to data bit N, bit N=0 preserves current value
* Bits [15:0]: data bits — actual values to be written

No additional signals are needed; mask and data are delivered in a single write transaction.

#### comment

This is for comments for a register.

* API/Key name
    * `comment`
* Cell location
    * Not supported
* Optional
    * Yes

## Attributes of Bit Field

### name

This is to specify name of a bit field. It should be unique within the parent register.

* API/Key name
    * `name`
* Cell position
    * (5 + n, 6)
* Optional
    * Yes

Name of the parent register will be copied as name of a bit field if not set.

### bit_assignment

This to specify bit assignment of a bit fields.

* API/Key name
    * `bit_assignment`
* Cell position
    * (5 + n, 7)
* Optional
    * No

A bit assignment consists of `width`, `lsb`, `sequence size` and `step` values.

* width
    * Width of a bit field
    * Default value: 1
* lsb
    * LSB position of a bit field
    * LSB will be calculated from the previous bit field if it is not specified
* sequence size
    * To specify how many bit fields are sequenced
    * Default value: 1
* step
    * Gap between each sequential bit fields
    * Default value: width

For Ruby, YAML, JSON and TOML formats, an associative array is used to describe above values. That is:

* Ruby

```ruby
bit_assignment width: 8, lsb: 0
bit_assignment width: 4, lsb: 0, sequence_size: 4, step: 8
```

* YAML

```yaml
bit_assignment: { width: 8, lsb: 0 }
bit_assignment: { width: 4, lsb: 0, sequence_size: 4, step: 8 }
```

* JSON

```json
"bit_assignment": { "width": 8, "lsb": 0 }
"bit_assignment": { "width": 4, "lsb": 0, "sequence_size": 4, "step": 8 }
```

* TOML

```toml
bit_assignment = { 'width' = 8, 'lsb' = 0 }
bit_assignment = { "width" = 4, "lsb" = 0, "sequence_size" = 4, "step" = 8 }
```

For spreadsheet, these values are concatenated by using colon `:` characters.

```
8
4:0:4:8
```

A bit assignment is not limited by width of data bus. For example, if width of data bus is 32 bits then following bit assignments are allowed.

* lsb: 32
* lsb: 0, width: 64
* lsb: 0, width: 16, sequence size: 4

Following examples shows actual bit assignments for each notations.

* lsb: 0
    * actual assignment
        * [0]
* lsb:0, width: 4
    * actual assignment
        * [3:0]
* lsb:0, width: 4, sequence_size: 4
    * actual assignments
        * [3:0]
        * [7:4]
        * [11:8]
        * [15:12]
* lsb:0, width: 8, sequence_size: 4, step: 16
    * actual assignments
        * [7:0]
        * [23:16]
        * [39:32]
        * [55:48]

### type

This is to specify to type of a bit field.

* API/Key name
    * `type`
* Cell location
    * (5 + n, 8)
* Optional
    * No

Allowed types are listed below:

* rw
    * normal read/write bit field
* rwtrg
    * rw bit field type with write/read trigger output signals
* ro
    * read only bit field
    * return value of the bit field specified by `reference` attribute if given
* rotrg
    * ro bit field type with read trigger output signal
* rof
    * read only bit field
    * return fixed value specified by `initial_value` attribute
* rohw
    * read only with valid signal for external value input
    * external value input will be taken in when `valid` signal is asserted
    * bit field specified by `reference` attribute is used as `valid` signal if given
* wrc
    * write/read clear bit field
    * write access behaves as-is
    * clear all bit when a bit field is read
* wrs
    * write/read set bit field
    * write access behaves as-is
    * set all bit when a bit field is read
* wo
    * write only bit field
* wotrg
    * wo bit field type with write trigger output signal
* rowo
    * bit field type combining ro and wo bit field types
* rowotrg
    * rowo bit field type with write/read trigger output signals
* rc
    * read clear bit field
    * set all bits to 0 when the bit field is read
    * bit field specified by `reference` attribute is used as `mask` if given
* w0c
    * write 0 clear bit field
    * set bits written 0 in to 0
    * bit field specified by `reference` attribute is used as `mask` if given
* w1c
    * write 1 clear bit field
    * set bits written 1 in to 0
    * bit field specified by `reference` attribute is used as `mask` if given
* wc
    * write clear bit field
    * clear all bits when a bit field is written
    * bit field specified by `reference` attribute is used as `mask` if given
* woc
    * write-only version of `wc` bit field type
* rs
    * read set bit field
    * set all bits to 1 when the bit field is read
    * all bits are set to 1 when the bit field is read
* w0s
    * write 0 set bit field
    * set bits written 0 in to 1
* w1s
    * write 1 set bit field
    * set bits written 1 in to 1
* ws
    * write set bit field
    * set all bits to 1 when a bit field is written
* wos
    * write-only version of `ws` bit field type
* w0t
    * write 0 toggle bit field
    * toggle bits written 0 in
* w1t
    * write 1 toggle bit field
    * toggle bits written 1 in
* rwc
    * read/write with `clear` bit field
    * all bits in the bit field will be cleared to 0 when `clear` signal is asserted
    * bit field specified by `reference` attribute is used as `clear` signal if given
* rws
    * read/write with `set` bit field
    * all bits in the bit field will be set to 1 when `set` signal is asserted
    * bit field specified by `reference` attribute is used as `set` signal if given
* rwe
    * read/write with `enable` bit field
    * can be written only when `enable` signals is 1
    * bit field specified by `reference` attribute is used as `enable` signal if given
* rwl
    * read/write with `lock` bit field
    * can be written only when `lock` signals is 0
    * bit field specified by `reference` attribute is used as `lock` signal if given
* rwhw
    * read/write with external value input bit field
    * external value input will be taken in when `valid` signal is asserted
    * bit field specified by `reference` attribute is used as `valid` signal if given
* w0crs
    * write 0 clear/read set bit field
    * set bits written 0 in to 0
    * set all bits when a bit field is read
* w1crs
    * write 1 clear/read set bit field
    * set bits written 1 in to 0
    * set all bits when a bit field is read
* wcrs
    * write clear/read set bit field
    * set all bits when a bit field is written
    * clear all bits when a bit field is read
* w0src
    * write 0 set/read clear bit field
    * set bits written 0 in to 1
    * set all bits to 0 when a bit field is read
* w1src
    * write 1 set/read clear bit field
    * set bits written 1 in to 1
    * set all bits to 0 when a bit field is read
* wsrc
    * write set/read clear bit field
    * clear all bits when a bit field is written
    * set all bits when a bit field is read
* w0trg
    * write 0 trigger bit field
    * assert trigger signals corresponding with bits written 0 in
* row0trg
    * bit field type combining ro and w0trg bit field types
* w1trg
    * write 1 trigger bit field
    * assert trigger signals corresponding with bits written 1 in
* row1trg
    * bit field type combining ro and w1trg bit field types
* w1
    * can be written first one after hard reset only
    * subsequent writes will be ignored
* wo1
    * write-only version of `w1` bit field type
* counter
    * read/write counter bit field
    * inremente count value when `up` signal is asserted
    * decremente count value when `down` signal is asserted
    * clear count value when `clear` signal is asserted
    * bit field specified by `reference` attribute is used as `clear` signal if given
* custom
    * see [[this page|'custom'-bit-field-type]] for details
* reserved
    * reserved bit field

### initial_value

This is to specify initial value of a bit field.

* API/Key name
    * `initial_value`
* Cell location
    * (5 + n, 9)
* Optional
    * Depend on type of bit field

There are three formats to specify initial value:

#### constant initial value

Specify a constant value. Specified value will be used as initial value of a bit field directly.

* Ruby

```ruby
initial_value 0x0
```

* YAML

```yaml
initial_value: 0x0
```

* JSON

```json
"initial_value": 0
```

* Spreadsheet

```
0x0
```

#### parameterized initial value

You need to use this format if you want to parameterize the initial value.
Specified value will be used as default value of the parameter to configure the initial value.

* Ruby

```ruby
initial_value default: 0x0
```

* YAML

```yaml
initial_value: { default: 0x0 }
```

* JSON

```json
"initial_value": { "default": 0 }
```

* Spreadsheet

```
default: 0x0
```

#### array initial value

You need to use this format if you want to specify initial values of each elements of sequential bit field or bit fields in an array register.

* Ruby

```ruby
initial_value [0x0, 0x1, 0x2, 0x3]
```

* YAML

```yaml
initial_value: [0x0, 0x1, 0x2, 0x3]
```

* JSON

```json
"initial_value": [0, 1, 2, 3]
```

* TOML

```toml
initial_value = [0x0, 0x1, 0x2, 0x3]
```

* Spreadsheet

```
0x0, 0x1, 0x2, 0x3
```

or

```
0x0
0x1
0x2
0x3
```

If sequential size is 4 and initial value setting is `[0, 1, 2, 3]` then initial value assignments are like below:

* bit_field[0]: 0x0
* bit_field[1]: 0x1
* bit_field[2]: 0x2
* bit_field[3]: 0x3

### reference

This is to specify reference bit field of a bit field.

* API/Key name
    * `reference`
* Cell location
    * (5 + n, 10)
* Optional
    * Depend on type of bit field

### comment

This is for comments for a bit field.

* API/Key name
    * `comment`
* Cell location
    * (5 + n, 11)
* Optional
    * Yes
