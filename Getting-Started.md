# Setting up the plugin

_Please ensure that the [Traincarts Plugin](https://www.spigotmc.org/resources/traincarts.39592/) is installed before proceeding. Traincarts Ticket Shop will not work without Traincarts installed_

## Installation

The first step to install Traincarts Ticket Shop is to drag the plugin jar into your server's plugin folder. After restarting the server, a new directory containing the plugin's configuration file and an SQLite database file should be created.

See the configuration section to finish setting up the plugin. The default settings should work fine as they are, but you may decide that you want or need something changed.

### SQLite

The default storage mechanism used by this plugin is SQLite. For larger servers, a more robust database solution would be preferable, but for smaller servers, SQLite should work well-enough. No additional changes need to be made if you choose to use SQLite.

You may change the database.database field within the config to change the default file name used for the database file. Note that changing this config option after already using the plugin will require that you also update the existing .db file name such that the plugin is able to find your database.

### MariaDB

This guide assumes you already have a basic understanding of working with MariaDB.

The first step for setting up Traincarts Ticket Shop to work with MariaDB is to create a new database and a user account for the plugin to use.

Traincarts Ticket Shop needs to be able to:
* Create, delete, and alter tables within the database.
* Insert, update, and delete rows.
* Select, and read data from, the database.

Ensure that these privileges are granted to the user account for the plugin.

After this has been done, you'll need to update the config file for the plugin with the new database information, including the database name, port, user account, and host.

After restarting the server, the plugin should automatically create the necessary tables within the database. Future plugin updates may need to make alterations to the table structure within the database, so it's important that the user account used for the plugin continues to have table creation, deletion, and alter privileges.