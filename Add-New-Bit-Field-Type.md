# Add New Bit Field Type

In this document, we will add a new bit field type named `counter` type to demonstrate how to add your own bit field type.
You can get this sample from [rggen-sample-plugin](https://github.com/rggen/rggen-sample-plugin).

## Specification of `counter` bit field type

This bit field type has the `count` ability:

* Increment `count` value when input named `i_up` is asserted
* Decrement `count` value when input named `i_down` is asserted
* Clear `count` value when input named `i_clear` is asserted
  * bit field within the same register block (reference bit field) can be used as `i_clear`
* Return `count` value as the read value
* Set any value to `count` value by using SW write access

## Add `counter` type

You can add a new bit field type by using the `RgGen.define_list_item_feature` method. You need to write properties of the bit field, code generation logic, etc., within the given block (code snippet abounded by `do`/`end` keyword).

There is a sample file named `foo.rb` in the `lib/rggen/my_plugin/bit_field/type` directory. Let's rename this file to `counter.rb`. You also need to change the last argument of the `define_list_item_feature` method from `:foo` to `:counter`. This argument means the name of bit field type.

```ruby
# lib/rggen/my_plugin/bit_field/type/counter.rb
RgGen.define_list_item_feature(:bit_field, :type, :counter) do
  # ...
end
```

You need to add path to the `counter.rb` file to the `spec.files` variable on the `lib/rggen/my_plugin.rb` file.

```ruby
# lib/rggen/my_plugin.rb
module RgGen
  module MyPlugin
    setup_plugin :'rggen-my-plugin' do |plugin|
      plugin.files [
        # relative path from my_plugin.rb
        'my_plugin/bit_field/type/counter'
      ]
    end
  end
end
```

You also need to enable `counter` bit field type. To do this, you need to edit the `lib/rggen/setup.rb` file like below.

```ruby
# lib/rggen/my_plugin/setup.rb
RgGen.register_plugin RgGen::MyPlugin do |builder|
  builder.enable :bit_field, :type, [:counter]
end
```

## Describe properties of `counter` bit field type

You need to add properties of a new bit field type to the `register_block` block within the `define_list_item_feature` method call. Following APIs are defined for this purpose.

* `read_write`/`read_only`/`write_only`
  * Specify access property
* `volatile`/`non_volatile`
  * Specify volatility
  * Default: `volatile`
* `initial_value`
  * Specify whether or not a bit field needs its initial value
  * Use `initial_value require: true` if initial value is needed
  * Nothing to do if initial value is not needed
* `reference`
  * Specify whether or not a bit field needs its reference bit field
  * Use `reference use: true` if reference bit field may be needed
  * Use `reference use: true, require: true` if reference bit field must be specified
  * Use `width` keyword if you need to specify required width
    * `reference use: true, width: 2`
  * Nothing to do if reference bit field is not needed

In case of `counter` bit field type:

* readable and writable
* volatile
  * `count` value can be changed by external input ports
* initial value is needed
* reference bit field can be used as the `i_clear` input and its width is 1 bit

Therefore, description of `counter` bit field type is like below.

```ruby
# lib/rggen/my_plugin/bit_field/type/counter.rb
RgGen.define_list_item_feature(:bit_field, :type, :counter) do
  register_map do
    read_write
    volatile
    initial_value require: true
    reference use: true, width: 1
  end
end
```

## Implement SystemVerilog RTL generation

You need to implement following items for SystemVerilog RTL generation.

* Port declarations
* Code snippet generation for an instance of bit field module

You can put them within the `sv_rtl` block.

### Add port declarations

You can add input/output port declarations by using `input`/`output` APIs within the `build` block.
For example:

```ruby
sv_rtl do
  build do
    input :value_in, {
      name: "i_#{fll_name}_value_in", width: 1,
      array_size: array_size, array_format: array_port_format
    }
  end
end
```

Arguments of `input`/`output` APIS are listed below:

* 1st argument
  * Handler name of the port
  * You can refer the port by using this name
* 2nd argument
  * You can specify properties of the port by using an associative array
    * name
      * Specify name of the port
      * You need to specify an unique name within the generated module
      * You can name the port uniquely by inserting `#{full_name}`
    * width
      * Specify width of the port
      * You can specify width of the bit field by notating `width: width`
    * array_size/array_format
      * Specify size of array of the port and format of array
      * You need to remain them as above

The `counter` bit field has following four ports:

* i_clear: 1 bit input
* i_up: 1 bit input
* i_down: 1 bit input
* o_count: `width` bits output

Therefore, port declarations of `counter` bit field type are as follows.

```ruby
sv_rtl do
  build do
    input :clear, {
      name: "i_#{full_name}_clear", width: 1,
      array_size: array_size, array_format: array_port_format
    }
    input :up, {
      name: "i_#{full_name}_up", width: 1,
      array_size: array_size, array_format: array_port_format
    }
    input :down, {
      name: "i_#{full_name}_down", width: 1,
      array_size: array_size, array_format: array_port_format
    }
    output :count, {
      name: "o_#{full_name}_count", width: width,
      array_size: array_size, array_format: array_port_format
    }
  end
end
```

However, there is a requirement that a reference bit field can be used as `i_clear`.
When a reference bit field is specified then the port declaration of `i_clear` should be removed.
You can know whether or not a reference bit field is specified by using `bit_field.reference?` API and
you need to put the declaration of `i_clear` to `if` statement.

Finally, port declarations of `counter` bit field type are as follows.

```ruby
sv_rtl do
  build do
    if !bit_field.reference?
      input :clear, {
        name: "i_#{full_name}_clear", width: 1,
        array_size: array_size, array_format: array_port_format
      }
    end
    input :up, {
      name: "i_#{full_name}_up", width: 1,
      array_size: array_size, array_format: array_port_format
    }
    input :down, {
      name: "i_#{full_name}_down", width: 1,
      array_size: array_size, array_format: array_port_format
    }
    output :count, {
      name: "o_#{full_name}_count", width: width,
      array_size: array_size, array_format: array_port_format
    }
  end
end
```

### Add code template

RgGen uses [ERB](https://en.wikipedia.org/wiki/ERuby), a standard template library for Ruby, as a template engine.
You need to create a code template for an instance of your bit field module by using ERB template.

First, let's review specification of the `counter` bit field module:

* module name
    * rggen_bit_field_counter
* parameters
    * WIDTH
        * Specify width of the counter
        * type: `int`
    * INITIAL_VALUE
        * Specify initial value of the counter
        * type: `bit [WIDTH-1:0]`
* input/output ports
    * i_clk/i_rst_n
        * clock & reset
    * bit_field_if
        * an interface port of which type is [rggen_bit_field_if](https://github.com/rggen/rggen-sv-rtl/blob/master/rggen_bit_field_if.sv)
        * read/write data, mask, etc. are exchanged via this interface port
    * i_clear/i_up/i_down
        * control ports for the counter
    * o_count
        * Show current count value

Skelton of the code template is below. Changeable parts (parameter overriding, port connection) are now blank.
You need to put it to `lib/rggen/my_plugin/bit_field/type に counter.erb`.

```erb
rggen_bit_field_counter #(
  .WIDTH          (),
  .INITIAL_VALUE  ()
) u_bit_field (
  .i_clk        (),
  .i_rst_n      (),
  .bit_field_if (),
  .i_clear      (),
  .i_up         (),
  .i_down       (),
  .o_count      ()
);
```

As following, the `main_code` mathod is called within `sv_rtl` block. This implements code generation.
In addition, `from_template: true` is given. This means that code snippet will be generated from
the template which has the same name and is on the same directory. In this case, `counter.erb` is
inferred from `counter.rb` as its template.

```ruby
sv_rtl do
  main_code :bit_field, from_template: true
end
```

### Implement code template

Code snippet within a pair of `<%=` and `%>` will be evaluated as Ruby code and its result will be inserted.
APIs which you can use for the code template are listed below:

* width
    * Width of the bit field
* initial_value
    * Initial (reset) value of the bit field
* clock
    * Identifier of clock input port
* reset
    * Identifier of reset input port
* bit_field_if
    * Identifier of instance of `rggen_bit_field_if`
    * Access information, e.g. write/read data, mask, etc., is exchanged via it
* loop_variables
    * List of loop variables (genvar)
    * You can an element of array port by using `port[loop_variables]`
* reference_bit_field
    * Handle to its reference bit field

In addition, you can also refer ports declared within `build` block by using their handle names.

Let's implement your code template by using the above APIs. Your code template would be as following.

```erb
rggen_bit_field_counter #(
  .WIDTH          (<%= width >),
  .INITIAL_VALUE  (<%= initial_value >)
) u_bit_field (
  .i_clk        (<%= clock %>),
  .i_rst_n      (<%= reset %>),
  .bit_field_if (<%= bit_field_if %>),
  .i_clear      (<%= clear[loop_varialbes] %>),
  .i_up         (<%= up[loop_variables] %>),
  .i_down       (<%= down[loop_variables] %>),
  .o_count      (<%= count[loop_variables] %>)
);
```

The `clear` input port does not exist if its reference bit field is specified.
In this case, you would get an error like below.

```
$ rggen --plugin ./lib/rggen/my_plugin/setup.rb --enable sv_rtl --output out sample/sample.yml
[NameError] undefined local variable or method `clear' for type:counter(bit_field@sv_rtl):#<Class:0x000055b05aa72ff0>
Did you mean?  caller
```

To fix this error, you need to add a method within `sv_rtl` block and to use this method instead of `clear`.
This method will return:

* reference_bit_field
    * when its reference bit field is specified
* clear[loop_varialbes]
    * when no reference bit field is specified

```ruby
sv_rtl do
  def clear_signal
    if bit_field.reference?
      reference_bit_field
    else
      clear[loop_variables]
    end
  end
end
```

```erb
rggen_bit_field_counter #(
  .WIDTH          (<%= width >),
  .INITIAL_VALUE  (<%= initial_value >)
) u_bit_field (
  .i_clk        (<%= clock %>),
  .i_rst_n      (<%= reset %>),
  .bit_field_if (<%= bit_field_if %>),
  .i_clear      (<%= clear_signal %>),
  .i_up         (<%= up[loop_variables] %>),
  .i_down       (<%= down[loop_variables] %>),
  .o_count      (<%= count[loop_variables] %>)
);
```

### Detail of rggen_bit_field_if

Access information, e.g. write/read data, mask, etc., are exchanged via this interface.

#### Signals

This interface has following signals.

* valid
    * Shows whether or not the register to which the bit field belongs is accessed
    * It's asserted one clock cycle per one access
* read_mask
    * Shows which bits are being read
* write_mask
    * Shows which bits are begin written
* write_data
    * Write data
* read_data
    * Read data
* value
    * Value used when the bit field is referred as a reference bit field
    * Normally, it is the same with read_data
    * You can set a different value if you need

#### Access Examples

Following image shows access examples.

![Access Examples](https://github.com/rggen/rggen/wiki/images/rggen_bit_field_if.png)

1. `read_mask` is `rm0` and `write_mask` is 0 so this access is a read access
2. `read_mask` is 0 and `write_mask` is `wm0` so this access is a write access
3. Sequential read and write accesses

## Implement UVM RAL model generation

Just like SystemVerilog RTL generation, you can implement UVM RAL model generation within the `sv_ral` block.
APIs which you can use to implement UVM RAL model generation are listed below:

* access
    * Specify the existing access type substituting the bit field type which you define
        * `access 'RW'`
    * Link to know pre-defined access types
        * https://verificationacademy.com/verification-methodology-reference/uvm/docs_1.2/html/files/reg/uvm_reg_field-svh.html#uvm_reg_field.set_access
* model_name
    * Specify the class name of bit field model defined by yourself
        * `model_name 'rggen_ral_foo_field'`

The `counter` bit field type can be regarded as **RW type with external controls**.
Therefore, UVM RAL model generation would be as following.

```ruby
RgGen.define_list_item_feature(:bit_field, :type, :counter) do
  sv_ral do
    access 'RW'
  end
end
```
