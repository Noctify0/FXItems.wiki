# FXItems Registry System

The Registry System is the backbone of FXItems. It allows you to register and manage your custom items, foods, commands, and event listeners in a modular way.

---

## ItemRegistry

Handles registration for all custom items, their recipes, and behaviors.

### Example: Registering a Custom Item

Suppose you made a class `MagicWand` in `com.noctify.Custom.ItemAttributes`.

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
    // Custom static methods for recipe, lore, etc. can also be added
}
```

#### Register it:
```java
//
//-------------------------------|
// WARNING - DO NOT MESS THIS UP |
// ------------------------------|
//
// Make sure the item name registered here has the same name as the class
// ExampleItem.java should be registered as "ExampleItem"
//

ItemRegistry.registerItem("MagicWand", MagicWand.class);
ItemRegistry.addRecipe(plugin, MagicWand.class); // Uses the getRecipe() method from your class
```

---

## FoodRegistry

Handles registration for custom foods, including effects, hunger/saturation, and recipes.

### Example: Registering Custom Food

Suppose you made a class `MagicApple` in `com.noctify.Custom.Foods`.

```java
public class MagicApple {
    public static ItemStack createItem() {
        ItemStack item = new ItemStack(Material.APPLE);
        ItemMeta meta = item.getItemMeta();
        meta.setDisplayName("§bMagic Apple");
        item.setItemMeta(meta);
        return item;
    }
    public static int getHungerPoints() { return 6; }
    public static float getSaturationPoints() { return 9.6f; }
    public static List<PotionEffect> getEffects() {
        return List.of(new PotionEffect(PotionEffectType.REGENERATION, 200, 1));
    }
    public static ShapedRecipe getRecipe(Plugin plugin, NamespacedKey key) {
        ShapedRecipe recipe = new ShapedRecipe(key, createItem());
        recipe.shape("GGG", "GAG", "GGG");
        recipe.setIngredient('G', Material.GOLD_INGOT);
        recipe.setIngredient('A', Material.APPLE);
        return recipe;
    }
}
```

#### Register it:
```java
FoodRegistry.registerFood(plugin, "MagicApple", MagicApple.class, null);
```
The fourth parameter allows you to add a custom behavior (see events page).

---

## CommandRegistry

Handles registration for custom commands.

### Example: Registering a Command

Suppose you have `MyCommand` in `com.noctify.Custom.Commands`.

```java
public class MyCommand implements CommandExecutor {
    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        // Command logic here
        return true;
    }
}
```

#### Register it:
```java
CommandRegistry.registerCommand(plugin, "mycommand", MyCommand.class);
```

---

## EventRegistry

Handles registration for Bukkit/Spigot event listeners.

### Example: Registering an Event Listener

Suppose you have `WelcomeEvent` in `com.noctify.Custom.Events`.

```java
public class WelcomeEvent implements Listener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welcome to the server!");
    }
}
```

#### Register it:
```java
EventRegistry.registerEvent(plugin, "WelcomeEvent");
```

---

## Best Practices

- Always use unique names when registering items, foods, commands, and events.
- Group your custom content by type in their respective subpackages for clarity.
- Register all content in the registry’s `initialize(Plugin plugin)` method.

---

### How Registries Are Created

When FXItems loads, it calls the `initialize` method of each registry. You should add your registrations inside these methods:
```java
public static void initialize(Plugin plugin) {
    registerItem("MagicWand", MagicWand.class);
    addRecipe(plugin, MagicWand.class);
    registerBehavior(plugin, "MagicWand", MagicWandBehavior.class);
    // ...register other items, foods, commands, events
}
```
Each registration method adds your content to a global map or list, making it available for use, crafting, and command execution.

---

**Next:** [Creating Custom Items (Full Guide)](Creating-Custom-Items.md)