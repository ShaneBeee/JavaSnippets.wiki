Create simple GUIs

## [**GUI JavaDocs**](https://shanebeee.github.io/JavaSnippets/com/shanebeestudios/snippets/gui/GUI.html)

## Setup:
Before using, make sure to setup your plugin for the GUI class (this is used for event listeners)   
Example (in your plugin's main class):
```java
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        GUI.setPlugin(this);
    }

}
```
## Examples:

In this example we create a simple custom GUI as a builder to do the following:
- Fill all the slots with an item (in this case I used black stained glass pane)
- Format slot 0 with an item (grass_block) to close the player's inventory and teleport them to spawn
- Format slot 1 with an item (diamond) to give the player a diamond       

Then we open the inventory to a player (runner = command sender)
```java
GUI.customBuilder(InventoryType.HOPPER, "Le Test Inv")
        .fill(fillItem)
        .formatSlot(0, spawnItem, data -> {
            Player player = data.getPlayer();
            player.closeInventory();
            player.teleport(spawnLocation);
        })
        .formatSlot(1, freeDiamond, data -> data.getPlayer().getInventory().addItem(new ItemStack(Material.DIAMOND)))
        .open(runner);
```

In this example we create a simple chest GUI as a builder, format the slots, but then return as an object, which we can open to a player
```java
GUI gui = GUI.chestBuilder(2, "Le Chest Inv")
        .fill(fillItem, data -> data.getPlayer().closeInventory())
        .formatSlot(1, spawnItem, data -> data.getPlayer().teleport(spawnLocation));
gui.open(runner);
```

In this example, we create a custom GUI as an Object. We then loop all available worlds to format slots to create a warp to each world, then open it to the player
```java
GUI spawns = GUI.customBuilder(InventoryType.HOPPER, "Spawns");
int i = 0;
for (World world : Bukkit.getWorlds()) {
    ItemStack itemStack = new ItemStack(Material.GRASS_BLOCK);
    ItemMeta itemMeta = itemStack.getItemMeta();
    itemMeta.setDisplayName(world.getName());
    itemStack.setItemMeta(itemMeta);

    spawns.formatSlot(i, itemStack, data -> {
        Player player = data.getPlayer();
        player.closeInventory();
        player.teleport(world.getSpawnLocation());
    });
    i++;
}
spawns.open(runner);
```