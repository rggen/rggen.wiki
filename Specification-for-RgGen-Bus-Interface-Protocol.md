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