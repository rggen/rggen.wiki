# Setup Plugin Project

RgGen has the template for custom plugin project.

https://github.com/rggen/rggen-plugin-template

You can start your plugin project from this template. To start your plugin project, click "Use this template" button on upper right side.

![Plugin template](https://github.com/rggen/rggen/wiki/images/plugin_template.png)

First you need to do following changes according to your plugin name.
(Let's say the plugin name 'rggen-my-plugin' in this document.)

* lib/rggen/plugin_template.rb
  * Change the file name
    * `plugin_template.rb` -> `my_plugin.rb'
  * Do following replacings
    * `PluginTemplate` -> `MyPlugin`
    * `rggen-plugin-template` -> `rggen-my-plugin`
    * `plugin_template` -> `my_plugin`
* lib/rggen/plugin_template
  * Change the directory name
    * `plugin_template` -> `my_plugin`
* lib/rggen/my_plugin/version.rb
  * Do following replacing
    * `PluginTemplate` -> `MyPlugin`
* lib/rggen/my_plugin/setup.rb
  * Do following replacings
    * `PluginTemplate` -> `MyPlugin`
    * `plugin_template` -> `my_plugin`

Let's print verbose version information to check if RgGen can load your plugin project. To tell location of your plugin project, you can use the `--plugin` runtime option or the `RGGEN_PLUGINS` environment variable.

```
$ rggen --plugin `pwd`/lib/rggen/my_plugin/setup.rb --verbose-version
```

or

```
$ export RGGEN_PLUGINS=`pwd`/lib/rggen/my_plugin/setup.rb:${RGGEN_PLUGINS}
$ rggen --verbose-version
```

Then, you will see the verbose version information like below.

```
$ rggen --verbose-version
RgGen 0.24
  - rggen-core 0.24.0
  - rggen-default-register-map 0.24.0
  - rggen-sv-rtl 0.24.0
  - rggen-sv-ral 0.24.0
  - rggen-markdown 0.20.0
  - rggen-spreadsheet-loader 0.19.0
  - rggen-my-plugin 0.1.0
```
