# Utility: CustomItemUtils & EffectUtils

These two utilities help you with item matching and potion effects.

---

## CustomItemUtils

### `boolean isCustomItem(ItemStack stack, Material material, String displayName)`
Checks if the item matches both the material and display name.

**Example:**
```java
if (CustomItemUtils.isCustomItem(item, Material.BLAZE_ROD, "§dMagic Wand")) {
    // Your logic here
}
```

---

### `ItemStack getCustomItem(Player player, Material material, String displayName)`
Gets a matching custom item from a player's inventory.

**Example:**
```java
ItemStack wand = CustomItemUtils.getCustomItem(player, Material.BLAZE_ROD, "§dMagic Wand");
if (wand != null) {
    // Player has the custom wand
}
```

---

## EffectUtils

### `void addEffectWhileHolding(Player player, Material material, PotionEffectType effect, int duration, int amplifier)`
Adds a potion effect as long as the player holds the specified item.

**Example:**
```java
EffectUtils.addEffectWhileHolding(player, Material.BLAZE_ROD, PotionEffectType.FIRE_RESISTANCE, 200, 1);
```
*Player receives Fire Resistance II while holding the item.*

---

### `void removeEffectTask(Player player)`
Removes the "while holding" effect task for the player.

---

### `boolean hasEffectTask(Player player)`
Checks if a player has an active effect task.

---

## Usage Patterns

- Grant passive effects to players holding special items.
- Check item identities for ability triggers.

---

**Example:**
```java
// Add effect while holding custom staff
EffectUtils.addEffectWhileHolding(player, Material.STICK, PotionEffectType.SPEED, 20, 2);

// Remove when needed (e.g. on logout)
EffectUtils.removeEffectTask(player);
```

---

**Next:** [Utility: ManaUtils, OneTimeCraftUtils, TeleportUtils](Utility-ManaUtils-OneTimeCraftUtils-TeleportUtils.md)