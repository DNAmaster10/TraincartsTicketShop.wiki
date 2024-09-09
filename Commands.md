# Using Commands

## General Overview

All Traincarts Ticket Shop commands are prefixed with the /tshop or /traincartsticketshop command prefix. Typing `/tshop` into the command bar will bring up a list of possible completions to use, and will only display commands which are available under a player's current permissions.

All Traincarts Ticket Shop commands can use double quotes (`"`) to use spaces within the command. Arguments surrounded with double quotes will be interpreted as a single argument. Using double quotes, however, is not essential when entering a command.

Display names, and other types of text which is displayed to the player, can contain chat colouring. The `&` symbol can be used to prefix certain letters to specify the chat colour.

The plugin's commands are divided up into multiple different categories.
* /tshop gui ... - Holds all gui-related commands.
* /tshop ticket ... - Holds all ticket-related commands.
* /tshop link ... - Holds all link-related commands.

## **Gui Commands**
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

### `/tshop gui rename`
Renames the gui to something else.

Format: `/tshop gui rename <Gui ID> <New Name>`

Examples:
* `/tshop gui rename testGui "This is a new name!"`
* `/tshop gui rename exampleGui "This is &1a new &bname with chat formatting!"`

### `/tshop gui setId`
Changes the ID of a gui.

Format: `/tshop gui setId <Old ID> <New ID>`

Examples:
* `/tshop gui setId testGui newGuiId`
* `/tshop gui setId exampleGui notExampleGui`

Note that any signs which point to the old gui ID will need to be updated.

### `/tshop gui transfer`
Transfers the gui from one player to another player.

Format: `/tshop gui transfer <Gui ID> <Player Username>`

Examples:
* `/tshop gui transfer testGui steve`
* `/tshop gui transfer exampleGui bob`

### `/tshop gui addEditor`
Adds another player as an editor to a Gui, allowing them to edit the given Gui.

Format: `/tshop gui addEditor <Gui ID> <Player Username>`

Examples:
* `/tshop gui addEditor testGui steve`
* `/tshop gui addEditor exampleGui bob`

Note that only the owner of a Gui, or a player with administrative privileges, is able to add an editor to a Gui.

### `/tshop gui removeEditor`
Removes a player as an editor of a gui.

Format: `/tshop gui removeEditor <Gui ID> <Player Username>`

Examples:
* `/tshop gui removeEditor testGui steve`
* `/tshop gui removeEditor exampleGui bob`

Note that only the owner of a Gui, or a player with administrative privileges, is able to remove an editor from a Gui.

### `/tshop gui searchLinks`
Allows a player to search for links within a gui using their display names.

Format: `/tshop gui searchLinks <Gui ID> <Search Term>`

Examples:
* `/tshop gui searchLinks testGui "Sunny Station"`
* `/tshop gui searchLinks exampleGui sunny`

### `/tshop gui searchTickets`
Allows a player to search for tickets within a gui using their display names.

Format: `/tshop gui searchTickets <Gui ID> <Search Term>`

Examples:
* `/tshop gui searchTickets testGui "Sunny Station"`
* `/tshop gui searchTickets exampleGui sunny`

## **Ticket Commands**
### `/tshop ticket create`
Creates a ticket shop ticket and gives it to the player.

Format: `/tshop ticket create <Traincarts Ticket Name> <Optional Display Name>`

Examples:
* `/tshop ticket create FLR_TICKET_1 "FLR to the Moon!"`
* `/tshop ticket create "dock railway" "Ticket to the Dock"`

### `/tshop ticket rename`
Changes the display name of a held ticket shope ticket item.

Format: `/tshop ticket rename <New Name>`

Examples:
* `/tshop ticket rename "Ticket to the Sun!"`
* `/tshop ticket rename "&1Chat Colour Format!"`

### `/tshop ticket setPurchaseMessage`
Adds a purchase message to the held ticket to be displayed when a ticket item is purchased.

Format: `/tshop ticket setPurchaseMessage <Purchase Message>`

Examples:
* `/tshop ticket setPurchaseMessage "Welcome to docklands railway!"`
* `/tshop ticket setPurchaseMessage "Head to platform 5 to use this ticket!"`

### `/tshop ticket setTraincartsTicket`
Sets the traincarts ticket tied to this ticket shop ticket

Format: `/tshop ticket setTraincartsTicket <Traincarts Ticket Name>`

Examples:
* `/tshop ticket setTraincartsTicket "FLR Rail 1"`
* `/tshop ticket setTraincartsTicket ocean_1`

## **Link Commands**
### `/tshop link create`
Creates a link item to another Gui.

Format: `/tshop link create <Linked Gui ID> <Optional Display Name>`

Examples:
* `/tshop link create testGui "Click me to go to TestGui!"`
* `/tshop link create exampleGui`

### `/tshop link rename`
Renames the held link item.

Format: `/tshop link rename <New Name>`

Examples:
* `/tshop link rename "Click me to go here!"`
* `/tshop link rename "&bChat Formatted!"`

### `/tshop link setDestinationPage`
Sets the destination page to open the destination Gui at.

Format: `/tshop link setDestinationPage <Page Number>`

Examples:
* `/tshop link setDestinationPage 4`
* `/tshop link setDestinationPage 0`