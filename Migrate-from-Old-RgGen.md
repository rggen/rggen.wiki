# Migrate from Old RgGen

There are some differences between version 0.9 and the old version. This wiki will describe migrate from the old RgGen.

## Configuration File

### Renaming Attribute Names

Some attributes are renamed. See the table below.

| Old Name                 | New Name               |
|:-------------------------|:-----------------------|
| data_width               | bus_width              |
| host_if                  | protocol               |
| unfold_sv_interface_port | fold_sv_interface_port |

### Changing Attribute Values

#### array_port_format

`vectored` value is one of allowed values of this attribute and this value is renamed. New name is `serialized`.

#### unfold_sv_interface_port

According to renaming attribute name, polarity of this attribute is also swapped. 

| Old Value    | New Value    |
|:-------------|:-------------|
| true/on/yes  | false/off/no |
| false/off/no | true/on/yes  |