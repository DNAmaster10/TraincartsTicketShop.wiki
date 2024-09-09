# Using Commands

## General Overview

All Traincarts Ticket Shop commands are prefixed with the /tshop or /traincartsticketshop command prefix. Typing `/tshop` into the command bar will bring up a list of possible completions to use, and will only display commands which are available under a player's current permissions.

All Traincarts Ticket Shop commands can use double quotes (`"`) to use spaces within the command. Arguments surrounded with double quotes will be interpreted as a single argument. Using double quotes, however, is not essential when entering a command.

Display names, and other types of text which is displayed to the player, can contain chat colouring. The `&` symbol can be used to prefix certain letters to specify the chat colour.

The plugin's commands are divided up into multiple different categories.
* /tshop gui ... - Holds all gui-related commands.
* /tshop ticket ... - Holds all ticket-related commands.
* /tshop link ... - Holds all link-related commands.

## Gui Commands

### `/tshop gui create`
Creates a new gui.

Format: `/tshop gui create <Gui ID> <Optional Name>`

Examples: 
* `/tshop gui create testGui "Test Gui"`
* `/tshop gui create exampleGui`

Gui IDs must be unique. If no name is entered, the Gui ID will be used as the name instead. Gui IDs are _case-insensitive_ when being accessed. Gui IDs can only contain ascii letters, numbers, dashes and underscores.

### `/tshop gui open`
Opens a gui in shop view.

Format: `/tshop gui open <Gui ID>`

Examples:
* `/tshop gui open testGui`
* `/tshop gui open exampleGui`

### `/tshop gui edit`
Opens a gui in edit view.

Format: `/tshop gui edit <Gui ID>`

Examples:
* `/tshop gui edit testGui`
* `/tshop gui edit exampleGui`

Refer to the section of this wiki relating to editing a gui for more information about how this view works.

### `/tshop gui info`
Displays information about a GUI in the chat window.

Format: `/tshop gui info <Gui ID>`

Examples:
* `/tshop gui info testGui`
* `/tshop gui info exampleGui`

### `/tshop gui delete`
Deletes a Gui and all of its contents.

Format: `/tshop gui delete <Gui ID>`

Examples:
* `/tshop gui delete testGui`
* `/tshop gui delete exampleGui`

Note that Gui deletion _cannot be undone_. A player must either own a Gui, or have the Gui delete administrator permission node enabled, in order to use this command. A window will be opened to confirm the deletion. It's always possible for the console, or a command block, to execute this command, regardless of who owns the gui. Note that executing this command from the console or from a command block _will not_ ask you to confirm the action.

### 