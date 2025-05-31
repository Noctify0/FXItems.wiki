# G | Creating Custom Events & Behaviors

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. What Are Custom Events and Behaviors?](#2-what-are-custom-events-and-behaviors)
- [3. Registering Custom Event Listeners](#3-registering-custom-event-listeners)
    - [3.1 Manual Registration](#31-manual-registration)
    - [3.2 Auto-Registration (for Large Projects)](#32-auto-registration-for-large-projects)
- [4. Writing Event Listener Classes](#4-writing-event-listener-classes)
    - [4.1 Basic Listener Example](#41-basic-listener-example)
    - [4.2 Advanced Patterns](#42-advanced-patterns)
- [5. Integration With FXItems Behaviors](#5-integration-with-fxitems-behaviors)
- [6. Common Use Cases](#6-common-use-cases)
- [7. Troubleshooting & Tips](#7-troubleshooting--tips)
- [8. See Also](#8-see-also)

---

## 1. Overview

Custom events and behaviors allow you to add new functionality to your plugin or addon, react to in-game events, and extend FXItems in powerful ways.  
FXItems lets you register Bukkit/Spigot event listeners and combine them with the FXItems behavior interfaces for complex logic.

---

## 2. What Are Custom Events and Behaviors?

- **Custom Event Listeners**: Java classes that implement Bukkit’s `Listener` interface and respond to Minecraft events (e.g., player movement, damage, crafting, etc.).
- **Behaviors**: FXItems-specific logic attached to items or foods, responding to FXItems hooks and events (see [E | Advanced: Custom Effects in FXItems](https://github.com/Noctify0/FXItems/wiki/E-%7C-Advanced:-Custom-Effects-in-FXItems)).

You can use both systems together for deep integration and advanced features.

---

## 3. Registering Custom Event Listeners

### 3.1 Manual Registration

Register listeners using the FXItems Registry API:

```java
Registry registry = new RegistryAPI();
registry.registerEvent(
    this,                // Your plugin instance
    MyCustomListener.class // Your class (implements Listener)
);
```

- Place registration in your plugin's `onEnable()` or initialization code.
- Listeners are active for as long as your plugin is enabled.

### 3.2 Auto-Registration (for Large Projects)

If you have many listeners, you can use a reflection-based registrar to auto-register all classes implementing `Listener` in a given package.  
This is similar to behavior auto-registration.

---

## 4. Writing Event Listener Classes

### 4.1 Basic Listener Example

```java
public class PlayerJumpListener implements Listener {
    @EventHandler
    public void onPlayerJump(PlayerJumpEvent event) {
        Player player = event.getPlayer();
        player.sendMessage("§aYou jumped!");
        // You can run any FXItems API calls here, e.g. give custom items, trigger effects, etc.
    }
}
```

- Each method handling an event must be annotated with `@EventHandler`.
- You can listen to **any Bukkit/Spigot event**, including custom ones from other plugins.

### 4.2 Advanced Patterns

- **Conditional Logic**: Only run code for players holding a specific FXItem.
    ```java
    @EventHandler
    public void onPlayerMove(PlayerMoveEvent event) {
        Player player = event.getPlayer();
        ItemStack held = player.getInventory().getItemInMainHand();
        if (CustomItemUtils.isCustomItem(held, "wind_boots")) {
            player.addPotionEffect(new PotionEffect(PotionEffectType.SPEED, 40, 1));
        }
    }
    ```
- **Combining With Behaviors**: Call methods on your FXItemBehavior from listeners for cross-feature logic.

---

## 5. Integration With FXItems Behaviors

- You can use event listeners to trigger FXItems abilities, apply cooldowns, modify mana, give/take items, and more.
- Use utility APIs (`CooldownUtils`, `ManaUtils`, etc.) inside your event handlers for full feature support.
- For **passive effects** (e.g., buffs while an item is in inventory), use `onPassive` in `FXItemBehavior` (see [E | Advanced: Custom Effects in FXItems](https://github.com/Noctify0/FXItems/wiki/E-%7C-Advanced:-Custom-Effects-in-FXItems)).

---

## 6. Common Use Cases

- Granting bonuses when players jump, sprint, or take damage while holding specific items.
- Blocking or customizing vanilla game events (e.g., preventing item drops, canceling teleportation).
- Creating new gameplay mechanics tied to FXItems (e.g., custom triggers, achievements, progression).
- Integrating with other plugins’ custom events.

---

## 7. Troubleshooting & Tips

- **Nothing happens?**  
  - Ensure your class implements `Listener` and your methods use `@EventHandler`.
  - Confirm you registered your listener in `onEnable()` (or via auto-registration).
  - Check server logs for errors.
- **Performance:**  
  - Keep event logic efficient—avoid heavy computation in common events like `PlayerMoveEvent`.
- **Conflicts:**  
  - If you override vanilla behavior, test with other plugins for compatibility.

---

## 8. See Also

- [B | The Registry System: Items, Foods, Commands, Events](https://github.com/Noctify0/FXItems/wiki/B-%7C-The-Registry-System:-Items,-Foods,-Commands,-Events)
- [E | Advanced: Custom Effects in FXItems](https://github.com/Noctify0/FXItems/wiki/E-%7C-Advanced:-Custom-Effects-in-FXItems)
- [I | Utility: CustomItemUtils](https://github.com/Noctify0/FXItems/wiki/I-%7C-Utility:-CustomItemUtils)
- [S | Auto-Registration System](https://github.com/Noctify0/FXItems/wiki/S-%7C-Auto-Registration-System)

---