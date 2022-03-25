# Configuration File

This document will describe basic structure of configuration file and allowed attributes.

## Basic Structure

Supported file formats are Ruby with description APIs, YAMl and JSON.

For Ruby, APIs are associated with configuration attributes; attribute name is equal to API name.
Thefore, you can write your configuration file in Ruby like below:

```ruby
bus_width 32
address_width 16
protocol :apb
```

For YAML and JSON, you can describe your configuration by using associative array notation.
Key names are used as attribute names so you can write your configuration file in YAML or JSON like below:

```yaml
bus_width: 32
address_width: 16
protocol: apb
```

```json
{
  "bus_width": 32,
  "address_width": 16,
  "protocol": "apb"
}
```

## Configuration Attributes

### bus_width

This is to specify width of data bus.

* Allowed value
    * grater than 8 and power of 2
* Default value
    * 32
* API/Key name
    * `bus_width`

### address_width

This is to specify width of address bus.

* Allowed value
    * positive value aligned with bus width
* Default value
    * 32
* API/Key name
    * `address_width`

### protocol

This is to specify host interface protocol.
Generated SystemVerilog RTL have an adapter module instance specified by this attribute.

* Allowed value
    * apb
      * AMBA APB protocol
    * axi4lite
      * AMBA AXI4-Lite protocol
    * wishbone
      * Wishbone protocol
      * Common RTL modules have not been implemented yet
* Default value
    * apb
* API/Kkey name
    * `protocol`

### array_port_format

This is specify how declare array ports for generated SystemVerilog RTL.

* Allowed value
    * packed
        * use packed array format
    * unpacked
        * use unpacked array format
    * serialized
        * serialize to one-dimension vector
* Default value
    * packed
* API/Key name
    * `array_port_format`

For example, a port declaration has following attributes:

* port name: o_foo
* direction: output
* width: 4
* array size: 2 x 4

Then, generated port declarations for each configuration are like below.

* packed

```systemverilog
output [1:0][3:0][3:0] o_foo
```

* unpacked

```systemverilog
output [3:0] o_foo[2][4]
```

* serialized

```systemverilog
output [31:0] o_foo
```

You can use any formats if you use generated SystemVerilog RTL inside SystemVerilog module.

You may not use unpacked format if you use generated SystemVerilog RTL inside legacy Verilog module or VHDL.
