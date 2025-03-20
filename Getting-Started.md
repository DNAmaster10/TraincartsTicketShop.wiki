# Creating a Gui
To create a Gui in Traincarts Ticket Shop, you can run:

```
/tshop gui create <Gui ID>
```

This will create a Gui with the specified Gui ID. The Gui ID will be used to reference the Gui in other commands. If you plan to use the Gui on signs, ensure that the ID is short enough to fit on a sign.

For example:

```
/tshop gui create testGui
```

Once created, a Gui can be opened for the first time using:

```
/tshop gui open <Gui ID>
```

To change the display name, or 'title' of the Gui, you can use:

```
/tshop gui rename <Gui ID> <New Name>
```

For example:

```
/tshop gui rename testGui "<yellow>This is a yellow title!"
```

### Adding tickets
Traincarts Ticket Shop uses custom ticket items, referred to as 'Ticket Shop Tickets'. These ticket items contain a reference to a Traincarts ticket, and when purchased, will give the player a 'vanilla' Traincarts ticket item.

There are two methods to create a Ticket Shop Ticket. Using a command, you can run:
```
/tshop ticket create <Traincarts Ticket Name>
```
This will give you a Ticket Shop Ticket item, which you can further customise.

To set the display name for a held ticket item, you can use:
```
/tshop ticket rename <New Display Name>
```
To set the purchase message for a ticket, you can use:
```
/tshop ticket setPurchaseMessage <New Purchase Message>
```
If enabled, a custom price can be set for the ticket, using:
```
/tshop ticket setPrice <New Price>
```
Alternatively, a Ticket Shop Ticket can be created by dragging a Traincarts Ticket into an edit Gui, which will automatically convert the Traincarts Ticket to a Ticket Shop Ticket item, which can be retrieved from the Gui for further editing.

Once obtained, tickets can be inserted into a Gui by running:
```
/tshop gui edit <Gui ID>
```
This will open an 'Edit Gui', which allows for Ticket Shop items to be inserted. Changes are saved automatically when going between pages, or when the Gui is closed.
![img.png](img.png)

### Links
A 'Link' in Traincarts Ticket Shop is a special item which allows for multiple Guis to be linked together. These functional similarly to a hyperlink in your browser, and when clicked, will open up a different Gui.

This allows for Guis to be divided up into different categories. For example, you may want to have a separate Gui for high-speed tickets and local line tickets.

To create a Link item, use:
```
/tshop link create <Gui ID>
```
The Gui ID parameter is the ID of the Gui to link to.

When run, the above command will give you a link item in your inventory.

To set the destination page of a held link item, you can run:
```
/tshop link setDestinationPage <Page Number>
```
When clicked, the link will try to open the destination Gui on the specified page.

Similarly to tickets, a Link item can be renamed using:

```
/tshop link rename <New Display Name>
```

To add a Link item to a Gui, simply open the Gui in edit mode, and drop the Link into the opened inventory.

For example, adding the Link to a Gui called 'Mainline Tickets', once clicked, will open the 'Subline Tickets' Gui.
![img_1.png](img_1.png)

### Gui Signs
Guis can be opened using in-game signs, instead of a command. The 'Sign Identifier' and line in which it should be entered can be changed in the config. By default, Gui signs use the following format:
```
[tshop]
<Gui ID> <Option Page Number>
Any other text
Any other text
```
For example:
```
[tshop]
testGui 3
Please click
me!
```
![sign_example.png](sign_example.png)

### Gui Editors
By default, only the owner of a Gui can edit its contents. In some cases, you may want to allow other players to edit your Gui.

To accomplish this, it's possible to add 'editors' to a Gui, who will be able to edit the Gui's contents.

To add an editor to a Gui, use:
```
/tshop gui addEditor <Gui ID> <Player Username>
```
For example:
``` 
/tshop gui addEditor testGui DNAmaster10
```
Editors can later be removed, using:
``` 
/tshop gui removeEditor <Gui ID> <Player Username>
```

a

a

a

a

a

a

a

a

a

a

a

a

a

a
