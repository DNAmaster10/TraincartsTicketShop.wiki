# Preliminary Requirements
Traincarts Ticket Shop depends on [Traincarts](https://github.com/bergerhealer/TrainCarts). Make sure that Traincarts is installed before following this guide.

The [Vault plugin](https://github.com/MilkBowl/Vault) is an **optional dependency**, but is required for economy support in conjunction with an economy plugin.

A permissions plugin such as [Luck Perms](https://luckperms.net/) is recommended to take advantage of the plugin's full functionality.

# Connecting a database
Traincarts Ticket Shop currently supports both MariaDB and SQLite. There are plans for future database type integration, such as PostgreSql.

For larger servers, MariaDB is generally the preferable option over SQLite as it's more robust. However, using Traincarts Ticket Shop with MariaDB requires additional configuration.

## SQLite
SQLite is the default database type used with Traincarts Ticket Shop. When the plugin is loaded for the first time, a database file will be created in the plugin's directory, alongside the config file. The name of this file can be changed by editing the `database.database` config option. 

For more information, refer to the [Configuration](#configuration) section of this guide.

## MariaDB
To use MariaDB with Traincarts Ticket Shop, first ensure you have MariaDB installed correctly. See [here](https://mariadb.com/kb/en/getting-installing-and-upgrading-mariadb/?utm_source=chatgpt.com) for a guide setting up MariaDB for the first time.

After MariaDB is installed, you'll need to create a database for Traincarts Ticket Shop to use. See the [Configuration](#configuration) section of this guide to see to how to set up the connection to MariaDB.

Traincarts Ticket Shop needs to be able to select, update, and modify data, rename, alter, and create new tables, even after the plugin has been installed. Ensure the user account for the plugin has adequate permission to do this. Without these permissions, the plugin will likely throw errors throughout the runtime.

Traincarts Ticket Shop will automatically create and modify the necessary tables on startup.

# Configuration
Once installed and run for the first time, a config file will be generated in the plugin's directory. A list of all configuration options and a short description of each setting can be found below.

To see the default configuration options, you can view a copy of the config file [here](https://github.com/DNAmaster10/TraincartsTicketShop/blob/master/src/main/resources/config.yml).

| Setting                                  | Possible Values / Examples         | Description                                                                                                                                                                                                                                                                                           |
|------------------------------------------|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `database.type`                          | sqlite,<br/>mariadb                | Defines the database type to be used by the plugin. Note that MariaDB requires additional configuration. See further below for more information for this.                                                                                                                                             |
| `database.database`                      | ticketshopdatabase                 | This option defines the file name for the database file used by SQLite, or the database name to connect to for MariaDB.                                                                                                                                                                               |
| `database.host`                          | localhost, 127.0.0.1, database.dev | The address through which to connect to the database. Only applies if you're using MariaDB.                                                                                                                                                                                                           |
| `database.port`                          | 3306                               | The port through which to connect to the database. Only applies if you're using MariaDB.                                                                                                                                                                                                              | 
| `database.user`                          | example_username                   | The username to use when connecting to the database. Only applies if you're using MariaDB.                                                                                                                                                                                                            |
| `database.password`                      | example_password                   | The password to use when connecting to the database. Only applies if you're using MariaDB.                                                                                                                                                                                                            |
| `SignIdentifier`                         | [tshop], [gui]                     | The text which must be typed on a sign to open a Gui when the sign is clicked.                                                                                                                                                                                                                        |
| `IdentifierLine`                         | 0 - 2                              | The line on a sign which the SignIdentifier must be entered. Note that room must be left below the Identifier to enter the GuiID.                                                                                                                                                                     |
| `PurchaseMessage`                        | You purchased a ticket!            | The message which is sent to the player when purchasing a ticket.                                                                                                                                                                                                                                     |
| `MaxPagesPerGui`                         | 25                                 | The maximum number of pages allowed in a Gui.                                                                                                                                                                                                                                                         |
| `UseEconomy`                             | true / false                       | Enables / disables economy features. Note that Vault must be installed for this to work.                                                                                                                                                                                                              |
| `EconomyMode`                            | default, guiOwners                 | When set to 'default', money is taken from the Player's account and nothing else. When set to 'guiOwners', the money taken from the player's account is transferred to the Gui Owner's account.                                                                                                       |
| `AllowCustomTicketPrices`                | true / false                       | Enables / disables custom ticket prices. When set to true, any tickets which already have custom ticket prices set will have their custom prices ignored, and all purchases will use the default price.                                                                                               |
| `DefaultTicketPrice`                     | 10.4, 6.0                          | The default price to be used for ticket purchases.                                                                                                                                                                                                                                                    |
| `MinTicketPrice`                         | 0.0, 13.2                          | The minimum price for a ticket when AllowCustomTicketPrices is set to true. Tickets which have already been created at a cheaper price than this will instead charge the minimum price allowed.                                                                                                       |
| `MaxTicketPrice`                         | 100.0, 10.4                        | The maximum price for a ticket when AllowCustomTicketPrices is set to true. Tickets which have already been created at a higher price than this will instead charge the maximum price allowed.                                                                                                        |
| `MaxStoredGuisPerPlayer`                 | 10, 20                             | The maximum number of Guis which can be 'cached' in the player's session. This affects the number of times a player can click the 'back' button before the 'stack' is cleared from the bottom up. Generally, this value should only need to be tweaked if the server is experiencing high memory use. |
| `DisableOnDatabaseModificationException` | true / false                       | When enabled, the plugin will automatically disable itself when an error occurs while modifying the database. Note that this *only* includes modifications, and not queries. It's recommended to leave this option enabled unless you know what you're doing.                                         |

# Permissions
Traincarts Ticket Shop uses a permission node for all commands to allow for improved flexibility. A full list of permission nodes available, and a short description of each permission, can be found below.

### Gui Permissions
| Permission                                | Description                                                         |
|-------------------------------------------|---------------------------------------------------------------------|
| `traincartsticketshop.gui.addeditor`      | Allows the owner of a Gui to add an editor to their Gui.            |
| `traincartsticketshop.gui.info`           | Allows a player to view information about a Gui.                    |
| `traincartsticketshop.gui.create`         | Allows a player to create a new Gui.                                |
| `traincartsticketshop.gui.edit`           | Allows a player to edit a Gui which they own or are an editor of.   |
| `traincartsticketshop.gui.open`           | Allows a player to open a Gui.                                      |
| `traincartsticketshop.gui.removeeditor`   | Allows a player to remove an editor from a Gui which they own.      |
| `traincartsticketshop.gui.rename`         | Allows a player to change the display name of a Gui which they own. |
| `traincartsticketshop.gui.search.tickets` | Allows a player to search the tickets within a Gui.                 |
| `traincartsticketshop.gui.search.links`   | Allows a player to search the links within a Gui.                   |
| `traincartsticketshop.gui.setid`          | Allows a player to change the ID of a Gui which they own.           |
| `traincartsticketshop.gui.delete`         | Allows a player to delete a Gui which they own.                     |
| `traincartsticketshop.gui.transfer`       | Allows a player to transfer Gui ownership of a Gui which they own.  |

### Ticket Permissions
| Permission                                          | Description                                                                             |
|-----------------------------------------------------|-----------------------------------------------------------------------------------------|
| `traincartsticketshop.ticket.create`                | Allows a player to create a Ticket Shop Ticket item.                                    |
| `traincartsticketshop.ticket.removepurchasemessage` | Allows a player to remove the purchase message from a ticket.                           |
| `traincartsticketshop.ticket.rename`                | Allows a player to change the display name of a held ticket.                            |
| `traincartsticketshop.ticket.settraincartsticket`   | Allows a player to change the corresponding Traincarts ticket for a Ticket Shop Ticket. |
| `traincartsticketshop.ticket.setpurchasemessage`    | Allows a player to set a custom purchase message for a ticket.                          |
| `traincartsticketshop.ticket.setprice`              | Allows a player to set a custom price for a ticket.                                     |

### Link Permissions
| Permission                                     | Description                                                    |
|------------------------------------------------|----------------------------------------------------------------|
| `traincartsticketshop.link.create`             | Allows a player to create a Link item.                         |
| `traincartsticketshop.link.rename`             | Allows a player to change the display name of a link item.     |
| `traincartsticketshop.link.setdestinationpage` | Allows a player to chang the destination page for a link item. |

### Admin Permissions
Traincarts Ticket Shop uses multiple 'administrator' permission nodes. These permissions allow the executor to bypass basic checks, such as whether they own a Gui or not. Generally, these permissions should be reserved for staff use only.

| Permission                                    | Description                                                                             |
|-----------------------------------------------|-----------------------------------------------------------------------------------------|
| `traincartsticketshop.admin.gui.addeditor`    | Allows a player to add an editor to a Gui which they do not own.                        |
| `traincartsticketshop.admin.gui.delete`       | Allows a player to delete a Gui which they do not own.                                  |
| `traincartsticketshop.admin.gui.edit`         | Allows a player to edit a Gui which they do not own and are not a registered editor of. |
| `traincartsticketshop.admin.gui.removeeditor` | Allows a player to remove an editor from a Gui which they do not own.                   |
| `traincartsticketshop.admin.gui.rename`       | Allows a player to change the display name of a Gui which they do not own.              |
| `traincartsticketshop.admin.gui.setid`        | Allows a player to change the Gui ID of a Gui which they do not own.                    |
| `traincartsticketshop.admin.gui.transfer`     | Allows a player to transfer a Gui which they do not own.                                |




