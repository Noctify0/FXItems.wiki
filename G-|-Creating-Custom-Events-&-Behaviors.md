# Creating Custom Events & Behaviors

Events and listeners allow you to react to gameplay actions and add custom server behavior.

---

## Step 1: Create the Listener Class

Recommended location: `com.noctify.Custom.Events`  
Implement the `Listener` interface and annotate your event handlers.

### Example: WelcomeEvent

```java
public class WelcomeEvent implements Listener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welcome to the server!");
    }
}
```

---

## Step 2: Register the Event

In `EventRegistry`:

```java
registerEvent(plugin, "WelcomeEvent");
```

---

## Step 3: Advanced — One-Time Crafting Listener

To make an item craftable only once per server:

### Example: LegendaryItemCraftListener

```java
public class LegendaryItemCraftListener implements Listener {
    @EventHandler
    public void onCraft(CraftItemEvent event) {
        if (event.getInventory().getResult() == null) return;
        if (OneTimeCraftUtils.hasBeenCrafted(MagicWand.class)) {
            event.setCancelled(true);
            event.getWhoClicked().sendMessage(ChatColor.RED + "This item can only be crafted once on this server!");
        }
    }
}
```

Register with:
```java
registerEvent(plugin, "LegendaryItemCraftListener");
```

---

## Step 4: Custom Item/Ability Events

You can use any Bukkit event for custom logic—examples:

- `PlayerInteractEvent` — Activate abilities on click
- `EntityDamageByEntityEvent` — Custom attacks or passive effects
- `PlayerItemConsumeEvent` — Extra effects on food/items

---

## Step 5: Using Utility Classes in Events

Call any utility (see docs) in your event handlers, e.g., cooldowns, mana, effects.

---

### Full Checklist for Events/Behaviors

- [x] Listener class with event handlers
- [x] Register in `EventRegistry`
- [x] (Optional) Use utility classes for advanced logic

---

**Next:** [Utility: CooldownUtils (Every Function & Example)](Utility-CooldownUtils.md)