Welcome to the TraincartsTicketShop wiki!

This wiki contains information about plugin usage, setup, and development information.

## Overview
Traincarts Ticket Shop (tshop) allows for the creation of Gui-based shops for purchasing tickets for the Traincarts plugin.

### Guis / Shops
To create a Gui or 'shop', simply run:

`/tshop gui create <Gui ID>`

A 'Gui ID' is a unique identifier for a Gui, and will need to be referenced within link items and on signs to open the Gui. Gui IDs are case-insensitive, and can only include letters, numbers, dashes, and underscores.

To create a Gui with the ID 'TestGui', we can run:

`/tshop gui create "TestGui"`

Once created, a Gui can be opened using:

`/tshop gui open <Gui ID>`

For full guidance on other Gui commands, see XYZ.

### Tickets
TShop uses custom ticket items as opposed to Traincarts Tickets. This allows for additional data to be stored within the items, such as a purchase message or a ticket price. These are commonly referred to as "Ticket Shop Tickets" or "TShop Tickets".

To create a TShop ticket, run:

`/tshop ticket create <Traincarts Ticket Name>`

This will give you a Ticket Shop Ticket which references the corresponding Traincarts ticket.

Alternatively, you can create a Ticket Shop Ticket by dragging and dropping a Traincarts Ticket into a Gui while in Edit View, which will automatically convert the ticket to a Ticket Shop Ticket.

For more info on tickets, see XYZ.

### Links
Links a powerful tool which allow Guis to be linked together. They function similarly to a hyperlink on a website, and will open a corresponding Gui. Links can be placed as items within a Gui, and can be clicked, like a link, while the Gui is opened.

To create a link item, run:

`/tshop link create <Gui ID>`

This will give you a link item which, when clicked, opens the corresponding Gui.

For more information on links, see XYZ.

### Gui Editors
It's possible to give permission to players other than the owner of a Gui to edit its contents.

To add an editor to a Gui, run:

`/tshop gui addEditor <Gui ID> <player username>`

This will add the specified player as an editor of the specified Gui. Only Gui owners can add or remove other editors.

For more information on Gui Editors, see XYZ.

## Display names and coloured text
Traincarts Ticket Shop uses the Brigadier command system. This allows for custom colour codes to be used in many areas, such as display names on items and Guis, as well as ticket purchase messages.

Display names and messages can contain spaces by surrounding the argument with double quotes. For example:

`/tshop gui setDisplayName TestGui "This is a title!"`

Colour names and codes can be used in the following format:

`/tshop gui setDisplayName TestGui "<red>This <#23f13d>is a title!"`

## Permissions
Traincarts Ticket Shop implements permission nodes for every command. This allows for improved flexibility when configuring the plugin for different permission groups. By default, all permissions are set to false, and must be enabled using a permissions manager.

Ticket Shop permissions are divided between admin permissions and player permissions, with the main difference being that admin permissions will allow a player to bypass certain checks. For example, the gui edit admin permission allows a player to edit a gui for which they do not own or are not a registered editor of. 

For a list of permission nodes and their purpose, see XYZ.

