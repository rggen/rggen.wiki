# Register Map Specifications

This document will describe basic structure of register map specifications and allowed attributes.

## Basic Structure

Supported file formats are listed below:

* Ruby with description APIs
* YAML/JSON
* Spreadsheet

### Ruby

There are three basic APIs to describe your register map:

* register_block
    * Describe attributes of a register block in the given block
    * Describe its followed registers by using the `register` API
* register
    * Describe attributes of a register in the given block
    * Describe its followed bit fields by using the `bit_field` API
* bit_field
    * Describe attributes of a bit field in the given block

You can use these APIs to write your regiter map specifications like below:

```ruby
register_block {
  # Describe attributes of register block here
  # E.G. block name, size
  name 'block_0'
  byte_size 256

  register {
    # Describe attributes of register here
    # E.G. register name, offset address
    name 'register_0'
    offset_address 0x00

    bit_field {
      # Describe attributes of bit field here
      # E.G. bit field name, bit assignment
      name 'bit_field_0'
      bit_assignment lsb: 0
    }
  }
}

```

In addition, there are APIs to describe for each attributes. Details will be describe in following sections.

You can get a detailed sample from [here](https://github.com/rggen/rggen/blob/master/sample/block_0.rb).

### YAML/JSON

You can describe each register block, register and bit field by using associative array notation. A key corresponds to name of an attribute and a value corresponds to value of an attributes. In addition, for register map, register block and register, there are special members named `register_blocks`, `registers` and `bit_fields`. Each of them contains an array containing for followed layers.

This is a simple sample by using YAML format.

```yaml
register_blocks: [
  {
    name: block_0,
    byte_size: 256,
    registers: [
      {
        name: register_0
        offset_address: 0x00
        bit_fields: [
          { name: bit_field_0, bit_assignment: { lsb: 0 }},
        ]
      }
    ]
  }
]
```

You can get a detailed sample from [here](https://github.com/rggen/rggen/blob/master/sample/block_0.yml).

### Spreadsheet

Following spreadsheet formats are supported:

* XLSX
* XLS
* OSD
* CSV

Description rules for spreadsheet format are listed below.

* Describe a register block by using one sheet
* Put attributes of a register block to 1st and 2nd cells of 3rd column.
* Start description of registers from 5th row
* Put attributes of registers to cells from 2nd to 5th
* Start description of bit fields from 6th column

![spreadsheet](https://github.com/rggen/rggen/wiki/images/spreadsheet.png)

You can get an sample XLSX file from [here](https://github.com/rggen/rggen/blob/master/sample/block_0.xlsx).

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

### Attributes of Register

#### name

This is to specify name of a register. It should be unique within a register block.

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
    * No

Two registers can share the same address range if access policies of these registers are different. That is:

| Access Policy 1 | Access Policy 2 | Share Address Range? |
|:----------------|:----------------|:---------------------|
| read-write      | read-write      | No                   |
| read-write      | read only       | No                   |
| read-write      | write-only      | No                   |
| read-only       | read-only       | No                   |
| write-only      | write-only      | No                   |
| read-only       | write-only      | Yes                  |

Offset address will be calcurated from the previous register if it is not specified.

#### size

This is to specify how many words a register contains. In this context, `word` means with of a register but not width of data bus.

* API/Key name
    * `size`
* Value format
    * integer (single dimension)
    * array of integer (multiple dimensions)
* Cell location
    * (5 + n, 4)
* Optional
    * Yes

Followings are sample notations for each formats.

* Ruby

```ruby
size 2
size [2, 3]
```

* YAML

```yaml
size: 2
size: [2, 3]
```

* JSON

```json
"size": 2
"size": [2, 3]
```

* Spreadsheet

```
2
[2, 3]
```

#### type

This is to specify type of a register.

* API/Key name
    * `type`
* Cell location
    * (5 + n, 5)
* Allowed register types
    * external
    * indirect
* Optional
    * Yes

##### external

This register type is to connect the address range of a register with an external module, e.g. SRAM, FIFO, other CSR module. Generated CSR modules will have interface (rggen_bus_if) port(s) named *`register_name`_bus_if*.

##### indirect

This register type is used to assign some registers to the same address range. These registers are distinguished by using *index bit fields* and you need to specify them.

There are two types of index bit field. One is *array index bit field* used as index of an array register. Another one is *value index bit field* used as an enable condition.

For Ruby, YAML and JSON formats, an array notation is used for the description. First element is name of register name: `indirect`. Rest elements are specifications of index bit fields. For array index bit fields, you only have to put name of an index bit field. For value index bit fields, you need to pack name of an index bit field and its value to an array. That is:

* Ruby

```ruby
type [:indirect, 'foo.foo_0', 'bar.bar_0', ['baz.baz_0', 0]]
```

* YAML

```yaml
type: [indirect, foo.foo_0, bar.bar_0, [baz.baz_0, 0]]
```

* JSON

```json
"type": ["indirect", "foo.foo_0", "bar.bar_0", ["baz.baz_0", 0]]
```

For spreadsheet format, type name and specifications of index fields are separated by a colon `:` character. Each specifications of index bit fields are separated by a newline `\n` or comma `,` characters. In addition, for value index bit fields, name of index bit field and its value are separated by a colon `:` character. That is:

```
indirect:
foo.foo_0
bar.bar_0
baz.baz_0:0
```

Followings are examples to show usage of index bit fields.

* FOO register
    * size: [2, 3]
    * array index bit fields
        * BAR.BAR_0 bit field
        * BAZ.BAZ_0 bit field

This example shows useage of array index bit fields.

BAR.BAR_0 and BAZ.BAZ_0 bit fields are used as index of FOO register. Only FOO[0][1] can be accessed when BAR.BAR_0 bit field is 0 and BAZ.BAZ_0 bit field is 1.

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

## Attributes of Bit Field

### name

This is to specify name of a bit field. It should be unique within a register.

* API/Key name
    * `name`
* Cell position
    * (5 + n, 6)
* Optional
    * No

### bit_assignment

This to specify bit assignment of a bit fields.

* API/Key name
    * `bit_assignment`
* Cell position
    * (5 + n, 7)
* Optional
    * No

A bit assignment consists of `lsb`, `width`, `sequence size` and `step` values.

* lsb
    * LSB position of a bit field
    * LSB will be calcurated from the previous bit field if it is not specified
* width
    * Width of a bit field
    * Default value: 1
* sequence size
    * To specify how many bit fields are sequenced
    * Default value: 1
* step
    * Gap between each sequential bit fields
    * Default value: width

For Ruby, YAML and JSON formats, an associative array is used to describe above values. That is:

* Ruby

```ruby
bit_assignment lsb: 0, width: 8
bit_assignment lsb: 0, width: 4, sequence_size: 4, step: 8
```

* YAML

```yaml
bit_assignment: { lsb: 0, width: 8 }
bit_assignment: { lsb: 0, width: 4, sequence_size: 4, step: 8 }
```

* JSON

```json
"bit_assignment": { "lsb": 0, "width": 8 }
"bit_assignment": { "lsb": 0, "width": 4, "sequence_size": 4, "step": 8 }
```

For spreadsheet, these values are concatenated by using colon `:` characters.

```
0:8
0:4:4:8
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
* ro
    * read only bit field
    * return value of the bit field specified by `reference` attribute if given
* rof
    * read only bit field
    * return fixed value specified by `initial_value` attribute
* wo
    * write only bit field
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
    * set bits written 1 in to 1
    * bit field specified by `reference` attribute is used as `mask` if given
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
* rwc
    * read/write with `clear` bit field
    * reset its value when `clear` signal is asserted
    * bit field specified by `reference` attribute is used as `clear` signal if given
* rwe
    * read/write with `enable` bit field
    * can be written only when `enable` signals is 1
    * bit field specified by `reference` attribute is used as `enable` signal if given
* rwl
    * read/write with `lock` bit field
    * can be written only when `lock` signals is 0
    * bit field specified by `reference` attribute is used as `lock` signal if given
* rws
    * read/write with `set` bit field
    * external value input will be taken in when `set` signal is asserted
    * bit field specified by `reference` attribute is used as `set` signal if given
* w0crs
    * write 0 clear/read set bit field
    * set bits written 0 in to 0
    * set all bits when the bit field is read
* w1crs
    * write 1 clear/read set bit field
    * set bits written 1 in to 0
    * set all bits when the bit field is read
* w0src
    * write 0 set/read clear bit field
    * set bits written 0 in to 1
    * set all bits to 0 when the bit field is read
* w1src
    * write 1 set/read clear bit field
    * set bits written 1 in to 1
    * set all bits to 0 when the bit field is read
* w0trg
    * write 0 trigger bit field
    * assert trigger signals corresponding with bits written 0 in
* w1trg
    * write 1 trigger bit field
    * assert trigger signals corresponding with bits written 1 in
* w1
    * can be written first one after hard reset only
    * subsequent writes will be ignored
* wo1
    * write-only version of `w1` bit field type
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
{ "initial_value": 0 }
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
{ "initial_value": { "default": 0 } }
```

* Spreadsheet

```
default: 0x0
```

#### array initial value

You need to use this format if you want to specify initial values of each elements of sequential bit field.
This format is allowed for sequenctial bit field only.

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
{ "initial_value": [0, 1, 2, 3] }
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
