# Use Generated RTL Modules and RAL Models

This document will describe how to integrate generated RTL modules and RAL models with your design.

## RTL Modules

RTL modules are composed of common modules.
You need to get these modules from repositories listed below and set an environment variable showing path to the repository.

| HDL Type      | Repository                                     | Env Variable Name       |
|:--------------|:-----------------------------------------------|:------------------------|
| SystemVerilog | https://github.com/rggen/rggen-sv-rtl.git      | RGGEN_SV_RTL_ROOT       |
| Verilog       | https://github.com/rggen/rggen-verilog-rtl.git | RGGEN_VERILOG_RTL_ROOT  |
| Veryl         | https://github.com/rggen/rggen-veryl-rtl.git   | (Veryl.toml dependency) |
| VHDL          | https://github.com/rggen/rggen-vhdl-rtl.git    | RGGEN_VHDL_RTL_ROOT     |

These repositories have also file lists for loading common modules.
You can load all common module by using these file lists.

These are example procedures.

For SystemVerilog:

```
$ git clone https://github.com/rggen/rggen-sv-rtl.git
$ export RGGEN_SV_RTL_ROOT=`pwd`/rggen-sv-rtl
$ simulator -f ${RGGEN_SV_RTL_ROOT}/compile.f path/to/your_csr.sv path/to/your_design.sv
```

For Verilog:

```
$ git clone https://github.com/rggen/rggen-verilog-rtl.git
$ export RGGEN_VERILOG_RTL_ROOT=`pwd`/rggen-verilog-rtl
$ simulator -f ${RGGEN_VERILOG_RTL_ROOT}/compile.f path/to/your_csr.v path/to/your_design.v
```

For VHDL:

```
$ git clone https://github.com/rggen/rggen-vhdl-rtl.git
$ export RGGEN_VHDL_RTL_ROOT=`pwd`/rggen-vhdl-rtl
$ simulator -f ${RGGEN_VHDL_RTL_ROOT}/compile.f path/to/your_csr.vhd path/to/your_design.vhd
```

#### Veryl

For Veryl, the common modules maintained at:

https://github.com/rggen/rggen-veryl-rtl

Add the dependency to the `[dependencies]` section in your `Veryl.toml` file:

```toml
[dependencies]
"rggen" = { github = "rggen/rggen-veryl-rtl", version = "0.7.0" }
```

### SVA Checkers

SystemVerilog common modules have some SVA checkers. You can enable SVA checkers by defining the `RGGEN_ENABLE_SVA` macro.

## RAL Models

RAL models are also composed of the common class library.
You need to get this library from the repository below and an environment variable showing path the repository.

| Repository                                | Env Variable Name |
|:------------------------------------------|:------------------|
| https://github.com/rggen/rggen-sv-ral.git | RGGEN_SV_RAL_ROOT |

```
$ git clone https://github.com/rggen/rggen-sv-ral.git
$ export RGGEN_SV_RAL_ROOT=`pwd`/rggen-sv-ral
$ simulator -f ${RGGEN_SV_RAL_ROOT}/compile.f path/to/your_csr_ral_pkg.sv path/to/your_tb.sv
```

### Use Enhanced RAL

[**TUE**](https://github.com/taichi-ishitani/tue) is an extension library for UVM and it includes extended and bug fixed version of UVM reg models.

You can use the above reg models as base classes of RgGen's common class library.
To do this, you need to get TUE from its GitHub repository and set an environment variable named `TUE_HOME` showing path to the repository.
In addition, you also need to define the `RGGEN_ENABLE_ENHANCED_RAL` macro.

```
$ git clone https://github.com/taichi-ishitani/tue.git
$ export TUE_HOME=`pwd`/tue
$ simulator \
  +define+RGGEN_ENABLE_ENHANCED_RAL \
  -f ${TUE_HOME}/compile.f \
  -f ${RGGEN_SV_RAL_ROOT}/compile.f path/to/your_csr_ral_pkg.sv path/to/your_tb.sv
```

## Backdoor Access

Generated RTL modules and RAL models support backdoor access without VPI routine.
This section will describe how to enable backdoor access feature.

### Enable APIs for Backdoor Access

Generated RTL modules have APIs for backdoor access.
To enable APIs, you need to add additional SystemVerilog package and module.
These package and module are put on the repository for common SystemVerilog modules so you need to clone the repository and set the `RGGEN_SV_RTL_ROOT` environment variable even if you use Verilog RTL or VHDL RTL.

* If you use VHDL modules, you need to use the `compile_without_backdoor_dummy.f` file list instead of the `compile.f` file list.

### Additional Setup for RAL Models

You also need an additional setup for RAL models:

* Tell HDL path to the correspond instance of the CSR module
    * Use `uvm_reg_block::set_hdl_path_root`

This is an example code snippet.

```SystemVerilog
ral_model.set_hdl_path_root("tb.dut.u_cfg_block_0");
```

### Compile

You also need to define the `RGGEN_ENABLE_BACKDOOR` macro.
This is an example command:

```
$ simulator \
  +define+RGGEN_ENABLE_BACKDOOR
  -f ${RGGEN_VERILOG_RTL_ROOT}/compile.f
  -f ${RGGEN_SV_RTL_ROOT}/compile_backdoor.f
  -f ${RGGEN_SV_RAL_ROOT}/compile.f
  path/to/your_csr.v \
  path/to/your_design.v \
  path/to/your_csr_ral_pkg.sv \
  path/to/your_tb.sv
```

## Sample Testbench

You can get sample testbenches for each HDLs. These testbenches can help you to understand how to use generated RTL modules and RAL models.

https://github.com/rggen/rggen-sample-testbench
