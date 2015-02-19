# The Inventory GUI API
Creating a new Menu is simple! Simply do the following:
`Menu menu = new Menu("Title", 1, true);`
The arguments are the String title, which supports ChatColor, the number of rows and if the Inventory should close upon click.

Next, you need to create an Item:
```
    MenuItem item = new MenuItem("Make Me Rich!", Material.DIAMOND) {
      @Override
      public void onClick(Player player) {
        //DO SOMETHING!
      }
    };
```
This is an abstract class, so you will need to specify the click action inside the creation method.

You can then add it to the menu with the addItem() method, and open the menu for a player with the open() method.

There are many extra arguments, which you will find upon investigation allowing for more control and flexibility.