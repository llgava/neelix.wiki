You can create events to be triggered when a subcommand is not executed correctly, for example if the player dont have the permission to use a specific subcommand.

> listener class
```java
public class MyCustomListener implements Listener {

  @EventHandler
  public void onSubcommandFail(NoPermissionForSubcommandEvent event) {
    Player player = event.getPlayerWithoutPermission();
    NeelixSubcommand subcommand = event.getSubcommand();

    player.sendMessage("You don't have permission to use the subcommand " + subcommand.getName());
    player.sendMessage("Permission required: " + subcommand.getPermission());
  }
}

```