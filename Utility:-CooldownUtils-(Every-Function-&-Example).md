# Utility: CooldownUtils (Every Function & Example)

`CooldownUtils` provides a complete system for managing per-player ability cooldowns.

---

## Function Reference

### `void setCooldown(UUID playerId, String abilityName, double seconds)`
Sets a cooldown for a specific ability for the player.

**Example:**
```java
CooldownUtils.setCooldown(player.getUniqueId(), "FireballAbility", 30);
```
*Sets a 30 second cooldown for "FireballAbility" for this player.*

---

### `boolean isOnCooldown(UUID playerId, String abilityName)`
Checks if a player is still on cooldown for the given ability.

**Example:**
```java
if (CooldownUtils.isOnCooldown(player.getUniqueId(), "FireballAbility")) {
    // Block ability use
}
```
*Returns true if the cooldown is active.*

---

### `double getRemainingCooldown(UUID playerId, String abilityName)`
Returns the remaining cooldown time in seconds.

**Example:**
```java
double secondsLeft = CooldownUtils.getRemainingCooldown(player.getUniqueId(), "FireballAbility");
```
*Returns seconds left. If not on cooldown, returns 0 or negative.*

---

### `void sendCooldownMessage(Player player, String abilityName, double secondsLeft)`
Sends a message to the player about how much time is left on cooldown.

**Example:**
```java
CooldownUtils.sendCooldownMessage(player, "FireballAbility", CooldownUtils.getRemainingCooldown(player.getUniqueId(), "FireballAbility"));
```
*Automatically formats a message with the ability name and time left.*

---

### `void clearCooldowns(Player player)`
Removes all cooldowns for a player.

---

### `void clearAllCooldowns()`
Clears all cooldowns for all players.

---

### `void saveCooldowns(File file)` / `void loadCooldowns(File file)`
Persists or loads cooldown data to/from disk.

---

## Usage Patterns

- Use cooldowns to prevent ability/item spam.
- Combine with item behaviors for balanced abilities.

---

**Example Integration:**

```java
if (CooldownUtils.isOnCooldown(player.getUniqueId(), "MagicWandAbility")) {
    CooldownUtils.sendCooldownMessage(player, "MagicWandAbility", CooldownUtils.getRemainingCooldown(player.getUniqueId(), "MagicWandAbility"));
    return;
}
CooldownUtils.setCooldown(player.getUniqueId(), "MagicWandAbility", 10);
```

---

**Next:** [Utility: CustomItemUtils & EffectUtils](Utility-CustomItemUtils-and-EffectUtils.md)