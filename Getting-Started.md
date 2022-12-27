# Getting Started

This document will describe how to write descriptions of your CSR, how to generate source files from the descriptions and how to integrate generated source files with your design.

## Configuration File

At first, you need to write a configuration file to describe common design information of your design, e.g. bus width, address width, bus protocol. Following file formats are supported.

* Ruby with description APIs
* YAML, JSON and TOML

You want to know detail of configuration file, see [[this page|Configuration File]].

## Register Map Specifications

Next, you need to write register map specifications to describe information of configuration and status registers (CSR) in your design. Following file formats are supported. RgGen can handle these files directly so you don't need any conversions.

* Ruby with description APIs
* YAML, JSON and TOML
* Spreadsheet (XLSX, XLS, OSD, CSV)
* [SiFive DUH](https://github.com/sifive/duh)
    * Optional
    * Need [rggen-duh](https://github.com/rggen/rggen-duh) plugin

You want to know detail of register map specifications, see [[this page|Register Map Specifications]].

## Generate Source Files

You can use the `rggen` executable to generate source files from your configuration file and register map specifications like below:

```
$ rggen --configuration your_configuration.yml your_register_map_1.rb your_register_map_2.rb
```

Then, `rggen` will write SystemVerilog RTL, UVM register models, C header files and Markdown documents to the current directory. Following table shows naming rule of generated source files.

| File Type          | Rule                                    |
|:-------------------|:----------------------------------------|
| SystemVerilog RTL  | `block_name`.sv/`block_name`_rtl_pkg.sv |
| UVM register model | `block_name`_ral_pkg.sv                 |
| C header file      | `block_name`.h                          |
| Markdown documents | `block_name`.md                         |

If you want to change the output directory you can add `-o/--output` option to the command:

```
$ rggen -c your_configuration.yml --output out your_register_map_1.rb your_register_map_2.rb
```

Then, source files will be written to the `out` directory.

If you want to know more details of `rggen` see help message:

```
$ rggen --help
```

## Use Generated Files

Generated SystemVerilog RTL and UVM register models are constructed by using common SystemVerilog modules and the UVM register model class package. You need to get them from GitHub repository and set environment variables to show their location.

| File Type          | GitHub Repository                     | Environment Variable |
|:-------------------|:--------------------------------------|:---------------------|
| SystemVerilog RTL  | https://github.com/rggen/rggen-sv-rtl | RGGEN_SV_RTL_ROOT    |
| UVM register model | https://github.com/rggen/rggen-sv-ral | RGGEN_SV_RAL_ROOT    |

```
$ git clone https://github.com/rggen/rggen-sv-rtl.git
$ export RGGEN_SV_RTL_ROOT=`pwd`/rggen-sv-rtl
$ git clone https://github.com/rggen/rggen-sv-ral.git
$ export RGGEN_SV_RAL_ROOT=`pwd`/rggen-sv-ral
```

Then, you can use generated files with your design. This command is an example simulation command:

```
$ simulator \
  -f $RGGEN_SV_RTL_ROOT/compile.f your_csr.sv your_design.sv \
  -f $RGGEN_SV_RAL_ROOT/compile.f your_csr_ral_pkg.sv your_testbench.sv
```

If EDA tool which you use does not support the recursive function call feature you need to define `RGGEN_NAIVE_MUX_IMPLEMENTATION` macro.

## Try RgGen!

RgGen has sample configuration files and register map specifications listed below.

* Configuration File
    * https://github.com/rggen/rggen-sample/blob/master/config.yml
    * https://github.com/rggen/rggen-sample/blob/master/config.json
* Register Map specifications (Ruby)
    * https://github.com/rggen/rggen-sample/blob/master/block_0.rb
    * https://github.com/rggen/rggen-sample/blob/master/block_1.rb
* Register Map specifications (YAML)
    * https://github.com/rggen/rggen-sample/blob/master/block_0.yml
    * https://github.com/rggen/rggen-sample/blob/master/block_1.yml
* Register Map specifications (XLSX)
    * https://github.com/rggen/rggen-sample/blob/master/block_0.xlsx

You can get these sample files from [here](https://github.com/rggen/rggen-sample/tree/master) and try to use RgGen by using them.

```
$ rggen -c config.yml block_0.rb block_1.rb
```

Execute the above command, you will get following SystemVerilog RTL, UVM RAL models, C header files and Markdown documents.

* SystemVerilog RTL
    * https://github.com/rggen/rggen-sample/blob/master/block_0.sv
    * https://github.com/rggen/rggen-sample/blob/master/block_0_rtl_pkg.sv
    * https://github.com/rggen/rggen-sample/blob/master/block_1.sv
    * https://github.com/rggen/rggen-sample/blob/master/block_1_rtl_pkg.sv
* UVM register model
    * https://github.com/rggen/rggen-sample/blob/master/block_0_ral_pkg.sv
    * https://github.com/rggen/rggen-sample/blob/master/block_1_ral_pkg.sv
* C header file
    * https://github.com/rggen/rggen-sample/blob/master/block_0.h
    * https://github.com/rggen/rggen-sample/blob/master/block_1.h
* Markdown document
    * https://github.com/rggen/rggen-sample/blob/master/block_0.md
    * https://github.com/rggen/rggen-sample/blob/master/block_1.md

In addition, RgGen has an sample testbench to show how to use generated UVM register model. You can get the testbench from [here](https://github.com/rggen/rggen-sample-testbench).
