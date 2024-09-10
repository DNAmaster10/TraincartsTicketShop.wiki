This section of the wiki is targeted at those interested in furthering their understanding of how the plugin works, and for those looking to contribute.

# Broad Overview
## Must-knows
Gui Names and Gui IDs are handled differently within the plugin code. While commands may prompt for a "Gui ID", we actually call these IDs "Gui Names" within the plugin code. This is due to the fact that, within the database, Guis are stored with both a numerical ID and a string "name". We decided it would be best to avoid this distinction within commands, since the player may find the naming confusing. They don't ever need access to the numerical ID, and all commands expect a "name". For the purposes of this guide, and the plugin's codebase:
* A variable called `guiId` is actually referring to the numerical ID in the database.
* A variable called `guiName` is actually referring to the unique name of a Gui.
* A variable called `guiDisplayName` is actually referring to the physical text displayed at the top of a gui or within a message.

We've opted to use the Bukkit.getScheduler.runTask() method, and other related methods, to switch between executing code synchronously and asynchronously. We found this to be more readable and easier to understand than scheduling methods held in a separate class.

## Commands 
### Command System
Currently, we're using a custom plugin "command system" for handling commands. There are plans to migrate over to something more robust, such as [Brigadier](https://github.com/Mojang/brigadier), or something similar, in the future.

Currently, most command related things can be found under the "commands" package.

When a command is executed, it is first routed through the `onCommand` method of the `CommandDispatcher` class. This method evaluates the first and second arguments used in the command to decide which method should be executed.

For example, the command `/tshop gui open` command will be routed through this method to the `OpenGuiCommandHandler().handle()` method.

Command handlers can extend from one of two possible classes. This being the `SyncCommandHandler` class, and the `AsyncCommandHandler` class. As the name implies, the `SyncCommandHandler` should be used for commands which do not require asynchronous functionality, while the `AsyncCommandHandler` should be used for commands which do.

For example, the `OpenGuiCommandHandler` requires database access in order to verify that the entered gui name is valid. All database queries need to be run asynchronously as to not block the main server thread. The `TicketRenameCommandHandler`, however, does not need to be run asynchronously, as it does not require database access.

Within all command handlers, you'll be able to find a couple of methods.
* checkSync() - Checks things such as syntax, whether the correct number of arguments have been entered etc
* checkAsync() (Async Command Handler only) - Checks whether things such as gui names are valid in the database
* execute() - Performs the actions for the command. This is run either sync or async, depending on the command handler it extends from.

### Tab completion
Tab completion refers to the ability to press "tab" while typing a command, and to have it autofill the next argument.

All tab completions within the plugin are first routed through the `MainTabCompleter` class. This class contains a method called `onTabComplete()`, which is called whenever someone types anything following the `/tshop` prefix. Text returned from this method will be displayed as a tab completion for the player.

Each sub-command within the plugin has its own tab completion class. These classes extend from the `ArgumentCompleter` class, which contains some base methods to be used, being the `getCompletions()` and `getNextArgumentCompletion()` methods respectively.

The `getCompletions()` method first determines whether the current argument has already been entered. If it has not, the method will return a list of possible completions to be used for this specific argument. If the argument _has_ already been entered, the `getNextArgumentCompletions()` method will be called. This method will then call the next tab completer based on the current entered argument.

The system currently in place could arguably be made at least slightly more performant. Multiple new tab completion classes have to be instantiated each time the player enters a new letter, and, in theory, it could be possible to avoid object instantiation completely here. This system will likely be changed as part of a larger command system update or refactor down-the-line.

# Event Handlers
The ticket shop plugin relies on multiple different event handlers in order to function. These event handlers can be found under the util.eventhandlers package.

Event handlers are called when their respective "event" gets fired. For example, the `PlayerQuitEventHandler`, which contains a method called `onPlayerQuit()`, is fired whenever a player disconnects from the server.

Most event handlers within the plugin will call other related methods in order to handle their corresponding event.

Inventory related events are used for recognizing and acting upon interactions with Guis. An important step within these class's handle method is to make sure the clicked inventory is in fact a Gui, and not an unrelated inventory. How this is done will be explained further in the section on Guis.

Many events, including most inventory events, can be cancelled by the plugin. For example, it's possible to cancel the event which is fired whenever a player adds an item to an inventory. This will cause the item to go back into the player's cursor. This can be used to ensure players are not able to withdraw items from the inventory when they shouldn't be able to, and can prevent players from putting items into the Gui when they shouldn't.

## InventoryClickEventHandler
This event is fired whenever a player clicks an open inventory, regardless of the type. For example, a player clicking inside a double chest will fire this event.

The event is used within Guis to handle button, link, and ticket clicks within the Gui. 
## InventoryCloseEventHandler
This event is fired whenever a player closes an open inventory by, for example, pressed "e" on their keyboard.

This is used for the edit Gui in order to save the contents of the inventory to the database.

An important thing to note is that this event is also fired when the player disconnects from the server, and also when a new inventory is opened. Going between pages within the edit Gui, despite not directly closing the Gui, will fire this event. This is because each page is actually a separate inventory, so opening the next page will close the inventory currently open. It's important to take this into account when saving inventories within the edit Gui.
## InventoryDragEventHandler
This event is fired whenever a player drags a stack of items across an inventory.

This is 