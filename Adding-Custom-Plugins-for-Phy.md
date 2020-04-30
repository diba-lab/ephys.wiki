Customization

The phy user directory is ~/.phy/, where ~ is your home directory. On Linux, it is typically /home/username/.phy/.

The phy user config file is ~/.phy/phy_config.py. It is a Python file. A default file is automatically created if needed.
Writing plugins for phy

You can extend the GUI by writing plugins. This involves the following steps:

    Make sure the plugin code is stored in a file that is loaded by phy.
    Write a plugin by creating a class deriving from phy.IPlugin
    Add the plugin name to the list of plugins loaded by the GUI.

1. Where to write the code

You can write the code either:

    In your phy user config file ~/.phy/phy_config.py
    Or in a separate Python file saved in ~/.phy/plugins/myplugin.py

Warning: make sure that the same plugin (using the same name) is not defined in two different places, otherwise it might not be loaded properly.
2. Writing the plugin

Here is an example of a "hello world" plugin:

from phy import IPlugin

class MyPlugin(IPlugin):
    def attach_to_controller(self, controller):
        print("Hello world!")

Put this code either in ~/.phy/phy_config.py or in ~/.phy/plugins/myplugin.py. If the latter, remove the possibly existing MyPlugin class definition in ~/.phy/phy_config.py.

When a plugin is activated, the attach_to_controller(controller) function is automatically called with the TemplateController instance as argument. This object gives you programmatic access to all objects, data, and views in the GUI.
3. Activating the plugin

Put this line in your ~/.phy/phy_config.py:

c.TemplateGUI.plugins = ['MyPlugin']

Then, launching the GUI should print Hello world!

## Change the number of waveforms and other features