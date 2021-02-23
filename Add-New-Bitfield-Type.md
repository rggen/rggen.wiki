# Add New Bitfield Type

In this document, we will add a new bit field type named `counter` type to demonstrate how to add your own bitfield type.

## Specification of `counter` bitfield type

This bitfield type has the `count` ability:

* Increment `count` value when input named `i_up` is asserted
* Decrement `count` value when input named `i_down` is asserted
* Clear `count` value when input named `i_clear` is asserted
  * Bitfield within the same register block (reference bitfield) can be used as `i_clear`
* Return `count` value as the read value
* Set any value to `count` value by using SW write access

## Add `counter` type

You can add a new bitfield type by using the `RgGen.define_list_item_feature` method. You need to write properties of the bitfield, code generation logic, etc., wihtin the given block (code snippet arounded by `do`/`end` keyword).

There is a sample file named `foo.rb` in the `lib/rggen/my_plugin/bit_field/type` directory. Let's rename this file to `counter.rb`. You also need to change the last argument of the `define_list_item_feature` method from `:foo` to `:counter`. This argument means the name of bitfield type.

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

You also need to enable `counter` bitfield type. To do this, you need to edit the `lib/rggen/setup.rb` file like below.

```ruby
# lib/rggen/my_plugin/setup.rb
RgGen.register_plugin RgGen::MyPlugin do |builder|
  builder.enable :bit_field, :type, [:counter]
end
```

## Describe properties of `counter` bitfield type

You need to add properties of a new bitfield type to the `register_block` block within the `define_list_item_feature` method call. Following APIs are defined for this purpose.

* `read_write`/`read_only`/`write_only`
  * Specify access property
* `volatile`/`non_volatile`
  * Specify volatility
  * Default: `volatile`
* `initial_value`
  * Specify whether or not a bitfield needs its initial value
  * Use `initial_value require: true` if initial value is needed
  * Nothing to do if initial value is not needed
* `reference`
  * Specify whether or not a bitfield needs its reference bitfield
  * Use `reference use: true` if reference bitfield may be needed
  * Use `reference use: true, require: true` if reference bitfield must be specified
  * Use `width` keyword if you need to specify required width
    * `reference use: true, width: 2`
  * Nothing to do if reference bitfield is not needed

In case of `counter` bitfield type:

* readable and writable
* volatile
  * `count` value can be changed by external input ports
* initial value is needed
* reference bitfield can be used as the `i_clear` input and its width is 1 bit

Therefore, description of `counter` bitfield type is like below.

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

## Implement SystemVerilog RTL Generation

under construction
