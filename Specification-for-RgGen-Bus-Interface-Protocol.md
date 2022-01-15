# Specification for RgGen Bus Interface Protocol

The RgGen bus interface protocol is a simple bus protocol using the handshake scheme like the AMBA APB protocol.
This protocol is used for:

* internal bus protocol converted from the host protocol which you are using
* access interface for [external register](Register-Map-Specifications#external) type

## Signal Descriptions

The RgGen bus interface has following signals:

* **valid**
    * Handshake signal indicates a bus access request is valid
    * Should be **HIGH** until the ready signal is **HIGH**
* **access**
    * Indicates a type of bus access
        * 0b10: read access
        * 0b11: write access
        * 0b01: posted write access
* **address**
    * Address
* **write_data**
    * Write data
* **strobe**
    * Write strobe
    * Indicates which byte lanes of **write_data** signal are active
* **ready**
    * Handshake signal indicates completion of a bus access
* **status**
    * Status of the bus access
        * 0b00: OKAY
        * 0b01: EX-OKAY
        * 0b10: Slave error
        * 0b11: Decode error
    * Meaning of the above encodings is same as bresp/rresp of AMBA AXI protocol
* **read_data**
    * Read data

## Typical Timing Diagrams

### Read Access

![Read Access](https://github.com/rggen/rggen/wiki/images/read_access.png)

### Write Access

![Write Access](https://github.com/rggen/rggen/wiki/images/write_access.png)

## Implementations

Bus adapter/bridge modules use the RgGen bus interface protocol. You can find implementations from repositories of RTL common modules.

* SystemVerilog
    * https://github.com/rggen/rggen-sv-rtl/blob/master/rggen_bus_if.sv
    * https://github.com/rggen/rggen-sv-rtl/blob/master/rggen_apb_adapter.sv
    * https://github.com/rggen/rggen-sv-rtl/blob/master/rggen_apb_bridge.sv
    * https://github.com/rggen/rggen-sv-rtl/blob/master/rggen_axi4lite_adapter.sv
    * https://github.com/rggen/rggen-sv-rtl/blob/master/rggen_axi4lite_bridge.sv
* Verilog
    * https://github.com/rggen/rggen-verilog-rtl/blob/master/rggen_apb_adapter.v
    * https://github.com/rggen/rggen-verilog-rtl/blob/master/rggen_apb_bridge.v
    * https://github.com/rggen/rggen-verilog-rtl/blob/master/rggen_axi4lite_adapter.v
    * https://github.com/rggen/rggen-verilog-rtl/blob/master/rggen_axi4lite_bridge.v
* VHDL
    * https://github.com/rggen/rggen-vhdl-rtl/blob/master/rggen_apb_adapter.vhd
    * https://github.com/rggen/rggen-vhdl-rtl/blob/master/rggen_apb_bridge.vhd
    * https://github.com/rggen/rggen-vhdl-rtl/blob/master/rggen_axi4lite_adapter.vhd
    * https://github.com/rggen/rggen-vhdl-rtl/blob/master/rggen_axi4lite_bridge.vhd