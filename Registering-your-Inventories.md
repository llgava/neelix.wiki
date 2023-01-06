Neelix allows the creation of inventories in a practical way with functionalities according to the type. It is possible to create `paginated` or `default` inventories.

## Creating your first Paginated Inventory

### Default Paginated Inventory
You can create a default paginated navigation passing no parameters to the NeelixPaginatedNavigation constructor. If you want to customize the navigation items, read more at [Creating Custom Navigation](#Creating-Custom-Navigation).

> main plugin class
```java
public class MyPlugin extends JavaPlugin {

  @Override
  public void onEnable() {
    Neelix.init(this);
    Neelix.getInventoryManager().registerInventory(
      new NeelixPaginatedInventory(54, "Minecraft Items", null, items, new NeelixPaginatedNavigation())
    );
  }
}
```
### What is the locked slots parameter?
The `lockedSlots` parameter allows the inventory to block the addition of items to certain slots, allowing for better aesthetics in inventory creation.

It is recommended to save locked slots in a configuration file, for example:

```yml
# avoid the inventory border
locked-slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 17, 18, 26, 27, 35, 36, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53]
```

**Remember:** Using locked slots will decrease the amount of items per page.

### Creating Inventory Items
Creating custom items allows the `onClick` event to be fired as soon as you click on it.

> BasicItem class
```java
public class BasicItem extends NeelixInventoryItem {
  public BasicItem(ItemStack item) {
    super(item);
  }

  @Override
  public void onClick(NeelixInventory inventory, Player whoClicked, int clickedSlot, ItemStack clickedItem) {
    whoClicked.sendMessage("You have received the item you clicked!")
    whoClicked.getInventory().addItem(clickedItem);
  }
}
```

### Creating Custom Navigation
The navigation of a page inventory consists of two main interactions:
  * Click on the item [NeelixNextInventoryPageItem](https://github.com/llgava/neelix/blame/main/api/src/main/java/net/llgava/items/NextInventoryPageItem.java)
  * Click on the item [NeelixPreviousInventoryPageItem](https://github.com/llgava/neelix/blame/main/api/src/main/java/net/llgava/items/PreviousInventoryPageItem.java)

When creating a new navigation, you need to create a new item responsible to go to next page and another to go to previous page.

> main plugin class
```java
public class MyPlugin extends JavaPlugin {

  @Override
  public void onEnable() {
    Neelix.init(this);
    Neelix.getInventoryManager().registerInventory(
      new NeelixPaginatedInventory(54, "Minecraft Items", null, items, new NeelixPaginatedNavigation(
        new NextInventoryPageItem(45, generateNavigationItem(Material.ARROW, ">>")),
        new PreviousInventoryPageItem(53, generateNavigationItem(Material.SPECTRAL_ARROW, "<<"))
      ))
    );
  }

  /** Build a new ItemStack to be used as Icon for navigation items. */
  private static ItemStack generateNavigationItem(Material material, String name) {
    ItemStack item = new ItemStack(material);
    ItemMeta meta = item.getItemMeta();

    meta.setDisplayName(ChatColor.RESET + name);
    item.setItemMeta(meta);

    return item;
  }
}
```

**Remember:** The chosen slot for the navigation items will be automatically added to the locked slots.
