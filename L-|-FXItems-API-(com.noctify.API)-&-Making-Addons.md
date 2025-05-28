# FXItems API (com.noctify.API) & Making Addons

FXItems exposes a public API in the `com.noctify.API` package, making it possible for other plugins or addons to integrate and extend FXItems.

---

## Getting the API

- Add FXItems as a dependency to your plugin.
- Import `com.noctify.API.*` in your code.

---

## Major API Functions

### `FXItemsAPI.registerCustomItem(String name, Class<?> itemClass)`
Register a new custom item from an external plugin/addon.

### `FXItemsAPI.registerCustomFood(String name, Class<?> foodClass)`
Register a new custom food from an addon.

### `FXItemsAPI.registerCustomBehavior(Plugin plugin, String itemName, Class<?> behaviorClass)`
Attach a custom behavior to an item.

### `FXItemsAPI.registerCustomCommand(Plugin plugin, String name, Class<?> commandClass)`
Register a command from your addon.

### `FXItemsAPI.registerCustomEvent(Plugin plugin, Class<?> listenerClass)`
Register a custom event listener.

### `FXItemsAPI.getRegisteredItems(): Map<String, Class<?>>`
Get a map of all registered item names and their classes.

### `FXItemsAPI.getRegisteredFoods(): Map<String, Class<?>>`
Get a map of all registered food names and their classes.

---

## Making Addons

- Write your own plugin and depend on FXItems.
- Use the API to register your custom content on plugin enable.
- You can use all utility classes and features from FXItems in your addon.

**Example:**
```java
public class MyAddon extends JavaPlugin {
    @Override
    public void onEnable() {
        FXItemsAPI.registerCustomItem("SuperSword", SuperSword.class);
        FXItemsAPI.registerCustomBehavior(this, "SuperSword", SuperSwordBehavior.class);
    }
}
```

---

## Best Practices

- Register your content in your plugin’s `onEnable()`.
- Check for FXItems presence and version if distributing your addon.

---

**Next:** [Advanced Techniques, Gotchas & FAQ](Advanced-Techniques-and-FAQ.md)