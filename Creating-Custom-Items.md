# Creating Custom Items

FXItems lets you create powerful custom items by implementing a Java class and using the registry.

## 1. Create the Item Class

Place your item class in `com.noctify.Custom.ItemAttributes` (recommended).

Example:
```java
public class MagicWand {
    public static ItemStack createItem() {
        ItemStack wand = new ItemStack(Material.BLAZE_ROD);
        ItemMeta meta = wand.getItemMeta();
        meta.setDisplayName("§dMagic Wand");
        meta.setLore(List.of("§7Casts powerful spells!"));
        wand.setItemMeta(meta);
        return wand;
    }
    // Optionally implement getRecipe(), getLore(), etc.
}
```

## 2. Register the Item

In `ItemRegistry`:
```java
registerItem("MagicWand", MagicWand.class);
addRecipe(plugin, MagicWand.class);
```

## 3. Add Item Behavior (Abilities)

For special abilities (e.g., right-click to cast a spell), make a Listener in `com.noctify.Custom.ItemBehavior`:

```java
public class MagicWandBehavior implements Listener {
    public MagicWandBehavior(Plugin plugin) {}
    @EventHandler
    public void onUse(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        if (!CustomItemUtils.isCustomItem(event.getItem(), Material.BLAZE_ROD, "§dMagic Wand")) return;
        // Ability code here (e.g., spawn fireball)
    }
}
```
Register the behavior:
```java
registerBehavior(plugin, "MagicWand", MagicWandBehavior.class);
```

## 4. Add a Recipe (Optional)

Implement a static `getRecipe(Plugin, NamespacedKey)` method, returning a `ShapedRecipe` or `ShapelessRecipe`.

## 5. Advanced: One-Time Crafting

To make an item craftable only once per server, register it with `OneTimeCraftUtils` (see the Events page).

---

Next: [Creating Custom Foods](Creating-Custom-Foods)