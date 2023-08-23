ItemBuilder allows you to create ItemStacks with chained methods.

## Example:
```java
ItemStack item = ItemBuilder.builder(Material.DIAMOND_AXE)
        .name("Mr Chopper")
        .addEnchant(Enchantment.DURABILITY, 3)
        .addEnchant(Enchantment.DIG_SPEED, 5)
        .addLore("Will Chop Super Fast")
        .addLore("Be Careful!!!")
        .customModelData(52)
        .item();
```

You could also do it in one line if you're feeling brave:
```java
ItemStack item = ItemBuilder.builder(Material.DIAMOND_AXE).name("Mr Chopper").addEnchant(Enchantment.DURABILITY, 3).addEnchant(Enchantment.DIG_SPEED, 5).addLore("Will Chop Super Fast").addLore("Be Careful!!!").customModelData(52).item();
```