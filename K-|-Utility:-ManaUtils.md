# K | Utility: ManaUtils

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. What is ManaUtils?](#2-what-is-manautils)
- [3. Basic Usage](#3-basic-usage)
- [4. API Reference](#4-api-reference)
- [5. Limitations & Gotchas](#5-limitations--gotchas)
- [6. See Also](#6-see-also)

---

## 1. Overview

`ManaUtils` is a utility in FXItems designed for **applying potion effects** to players.  
It is meant for giving players temporary buffs (such as speed, strength, regeneration, etc.) programmatically from items, foods, or events.

---

## 2. What is ManaUtils?

- `ManaUtils` provides helper methods for applying potion effects to a player.
- It **does not** provide a full mana system or custom resource tracking—its purpose is only to add Bukkit `PotionEffect`s in a convenient way.
- Typical usage: grant effects when a player right-clicks an item, eats food, or triggers an event.

---

## 3. Basic Usage

### Example: Give Speed II for 10 seconds

```java
ManaUtils.addPotionEffect(player, PotionEffectType.SPEED, 200, 1); // 200 ticks = 10 seconds, amplifier 1 (Speed II)
```

### Example: Give Regeneration I for 5 seconds

```java
ManaUtils.addPotionEffect(player, PotionEffectType.REGENERATION, 100, 0); // amplifier 0 = level I
```

---

## 4. API Reference

```java
// Adds a potion effect to a player
void ManaUtils.addPotionEffect(Player player, PotionEffectType type, int durationTicks, int amplifier);

// Removes a potion effect from a player
void ManaUtils.removePotionEffect(Player player, PotionEffectType type);

// Checks if a player currently has a specific potion effect
boolean ManaUtils.hasPotionEffect(Player player, PotionEffectType type);
```

- `type`: The Bukkit `PotionEffectType` (e.g., `PotionEffectType.INVISIBILITY`)
- `durationTicks`: Duration (20 ticks = 1 second)
- `amplifier`: The effect level (0 = level I, 1 = level II, ...)

---

## 5. Limitations & Gotchas

- **No mana tracking:** This utility does **not** track a custom resource called "mana"—it is only for potion effects.
- **No persistence:** Potion effects disappear when their duration ends, and are not saved on logout.
- **One effect at a time:** Adding a new effect of the same type will overwrite the previous one for that player.
- **If you want a full mana system:** You need to implement your own or use another plugin.

---

## 6. See Also

- [J | Utility: EffectUtils](https://github.com/Noctify0/FXItems/wiki/J-%7C-Utility:-EffectUtils)
- [H | Utility: CooldownUtils](https://github.com/Noctify0/FXItems/wiki/H-%7C-Utility:-CooldownUtils)
- [E | Advanced: Custom Effects in FXItems](https://github.com/Noctify0/FXItems/wiki/E-%7C-Advanced:-Custom-Effects-in-FXItems)

---