Welcome to the TraincartsTicketShop wiki!

This wiki contains information about plugin usage, setup, and development information.

## Overview
Traincarts Ticket Shop (tshop) allows for the creation of Gui-based shops for purchasing tickets for the Traincarts plugin.

- For information on how to use the plugin, read the [Getting Started](https://github.com/DNAmaster10/TraincartsTicketShop/wiki/Getting-Started) page of this Wiki.
- For information on how to install the plugin, read the [Installation](https://github.com/DNAmaster10/TraincartsTicketShop/wiki/Installation) paeg of this Wiki.
- For information about how the plugin works, read the XYZ page of this Wiki.

### Coloured Display Names and Text
Traincarts Ticket Shop uses the Brigadier command system for commands. This allows for colours and other formatting to be used in many Display Names and other text within the plugin.

Command arguments can be surrounded in double quotes (`" "`) to allow for spaces to be used.

For example:
```
"<yellow>This is <#34da49>a test!"
```
... will produce the following text in-game:

<span style="color: yellow;">This is <span style="color: #34da49;">a test!</span></span>

### Permissions
Traincarts Ticket Shop implements permission nodes for every command. This allows for improved flexibility when configuring the plugin for different permission groups. By default, all permissions are set to false, and must be enabled using a permissions manager.

Ticket Shop permissions are divided between admin permissions and player permissions, with the main difference being that admin permissions will allow a player to bypass certain checks. For example, the gui edit admin permission allows a player to edit a gui for which they do not own or are not a registered editor of. 

For a list of permission nodes and their purpose, see [here](https://github.com/DNAmaster10/TraincartsTicketShop/wiki/Installation#permissions).

### Configuration
For a list of configuration options and their purpose, see [here](https://github.com/DNAmaster10/TraincartsTicketShop/wiki/Installation#configuration).