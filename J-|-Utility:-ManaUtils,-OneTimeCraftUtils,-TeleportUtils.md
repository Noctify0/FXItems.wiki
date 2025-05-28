# Utility: ManaUtils, OneTimeCraftUtils, TeleportUtils

These utilities support advanced item and gameplay mechanics.

---

## ManaUtils

### `boolean useMana(Player player, int amount)`
Attempts to spend mana; returns false if not enough mana.

**Example:**
```java
if (!ManaUtils.useMana(player, 10)) {
    player.sendMessage(ChatColor.RED + "Not enough mana!");
    return;
}
```

---

### `void setMana(Player player, int amount)`
Sets the player's mana.

### `int getMana(Player player)`
Gets current mana value.

### `void addMana(Player player, int amount)`
Adds to the player's mana.

### `int getMaxMana(Player player)`
Gets the maximum mana for the player.

### `void showManaBar(Player player)`
Displays or updates a visual mana bar.

---

## OneTimeCraftUtils

### `void registerOneTimeItem(Class<?> itemClass)`
Marks an item as craftable only once.

### `boolean hasBeenCrafted(Class<?> itemClass)`
Checks if the one-time item was already crafted.

---

## TeleportUtils

### `void teleportPlayer(Player player, Location location, int delayTicks, boolean particles, boolean sound, boolean safe)`
Teleports the player to a location, optionally with delay, particles, sound, and safety check.

**Example:**
```java
TeleportUtils.teleportPlayer(player, target, 40, true, true, true);
```
*Teleports with a 2-second delay, particles, sound, and safe location check.*

---

### `void cancelTeleport(Player player)`
Cancels a pending teleport.

---

## Usage Patterns

- Mana bars for RPG abilities.
- Legendary (one-time) items.
- Safe, fancy player teleportation.

---

**Next:** [Utility: EntitySizeUtils & ProjectileUtils](Utility-EntitySizeUtils-and-ProjectileUtils.md)