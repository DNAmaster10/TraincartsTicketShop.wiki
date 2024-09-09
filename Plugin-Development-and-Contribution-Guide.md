This section of the wiki is targeted at those interested in furthering their understanding of how the plugin works, and for those looking to contribute.

# Broad Overview
## Commands 
### Command System
Currently, we're using a custom plugin "command system" for handling commands. There are plans to migrate over to something more robust, such as [Brigadier](https://github.com/Mojang/brigadier), or something similar, in the future.

Currently, most command related things can be found under the "commands" package.

When a command is executed, it is first routed through the `onCommand` method of the `CommandDispatcher` class. This method evaluates the first and second arguments used in the command to decide which method should be executed.

For example, the command `/tshop gui open` command will be routed through this method to the `OpenGuiCommandHandler().handle()` method.