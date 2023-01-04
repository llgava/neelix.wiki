Neelix allows the creation of inventories in a practical way with functionalities according to the type. It is possible to create `paginated` or `default` inventories.

## Creating your first Paginated Inventory

### Default Paginated Inventory
Using the default paginated inventory settings will create the default [Navigation Items](#Creating-Navigation-Items) `Material.ARROW` to be added to the top left and right of the inventory.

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
locked-slots: [1, 2, 3, 4, 5, 6, 7, 9, 17, 18, 26, 27, 35, 36, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53]
```

**Remember:** Using locked slots will decrease the amount of items per page.
