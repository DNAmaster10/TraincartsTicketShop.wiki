The following page contains a list of all configuration options, and a description of what they do.

### database
Holds configuration options for the database.

### database.type
Describes the database type which the plugin will be using.

Valid options:
* `sqlite` - The SQLite database implementation.
* `mariadb` - The MariaDB database implementation.

Default: `sqlite`

### database.database
Describes the database name which the plugin will connect to.

Default: `dbname`

### database.host
Describes the address of the database host. This option is ignored when you are using SQLite.

Default: `localhost`

### database.port
Describes the port the plugin will use to connect to the database. This option is ignored when you are using SQLite.

Default `3306`

### database.user
Describes the username for the user account the plugin will use when connecting to the database. This option is ignored when you are using SQLite.

Default: `admin`

### database.password
Describes the password for the user account the plugin will use when connecting to the database. This option is ignored when you are using SQLite.

Default: `password`

### SignIdentifier
Describes the text which the plugin will scan for in order to determine whether the sign is a Traincarts Ticket Shop sign.

Default: `[tshop]`

### MaxPagesPerGui
Describes the maximum allowed number of pages per GUI.

Default: `50`

### MaxStoredGuisPerPlayer
Describes the maximum number of GUIs which can be stored in a player's "session" when using the plugin. This is used with the back button. When using a link within a GUI, the current GUI will be stored within the player's "session" before linking to the new one. This is then used for when the player clicks the back button in order to return to the previous GUI. In essence, this parameter controls the maximum number of times a player can click the back button. 

Default: `50`

### DisableOnDatabaseModificationException
When set to true, the plugin will automatically disable itself when an error occurs writing to the database. Note that this option _only_ applies to write actions. Failed database reads _will not_ cause the plugin to disable itself. This has been put in place as a failsafe to prevent further damage to the database should a modification exception occur. Restarting the server should also restart the plugin in the event that it gets disabled. It's recommended to leave this option enabled.

Default: `true`

### ConfigVersion
This config option should never be changed. The plugin uses it between updates to determine whether it needs to update your configuration file.