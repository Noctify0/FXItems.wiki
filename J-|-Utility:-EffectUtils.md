# J | Utility: EffectUtils

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. What is EffectUtils?](#2-what-is-effectutils)
- [3. Basic Usage: Applying Effects](#3-basic-usage-applying-effects)
- [4. API Reference](#4-api-reference)
- [5. Advanced Patterns](#5-advanced-patterns)
- [6. Troubleshooting & Notes](#6-troubleshooting--notes)
- [7. See Also](#7-see-also)

---

## 1. Overview

`EffectUtils` is a core utility in FXItems for handling common Minecraft effects such as **potion effects**, **particles**, **sounds**, and more.  
It is designed to make applying, stacking, and customizing effects on players and entities simple and reliable, with a concise API.

---

## 2. What is EffectUtils?

- A set of static methods (or interface methods, depending on version) for applying visual and audio effects.
- Used in `FXItemBehavior`, `FXFoodBehavior`, event listeners, and anywhere you want to create feedback for actions or abilities.
- Handles **potion effects**, **particles**, **sounds**, **titles**, and more.

---

## 3. Basic Usage: Applying Effects

### Applying a Potion Effect

```java
EffectUtils.applyPotionEffect(player, PotionEffectType.SPEED, 100, 1, true); // 5 seconds, amplifier 1, show particles
```

### Spawning Particles

```java
EffectUtils.spawnParticles(player.getWorld(), Particle.CRIT, player.getLocation(), 20, 0.3, 1, 0.3, 0);
```

### Playing a Sound

```java
EffectUtils.playSound(player, Sound.ENTITY_PLAYER_LEVELUP, 1.0f, 1.0f);
```

---

## 4. API Reference

### Potion Effects

```java
// Apply a potion effect
void EffectUtils.applyPotionEffect(
    LivingEntity entity,
    PotionEffectType effectType,
    int durationTicks,
    int amplifier,
    boolean showParticles
);
```
- `entity`: Target player or mob.
- `effectType`: E.g., `PotionEffectType.REGENERATION`.
- `durationTicks`: 20 ticks = 1 second.
- `amplifier`: 0 = level 1, 1 = level 2, etc.
- `showParticles`: true to show effect particles.

### Particles

```java
// Spawn particles at a location
void EffectUtils.spawnParticles(
    World world,
    Particle particle,
    Location location,
    int count,
    double offsetX,
    double offsetY,
    double offsetZ,
    double extra
);
```
- Offsets control spread; `extra` is speed or color depending on particle.

### Sounds

```java
// Play a sound to a player
void EffectUtils.playSound(
    Player player,
    Sound sound,
    float volume,
    float pitch
);

// Play a sound at a location
void EffectUtils.playSound(
    World world,
    Location location,
    Sound sound,
    float volume,
    float pitch
);
```

### Titles and Actionbars

```java
// Send a title to a player
void EffectUtils.sendTitle(
    Player player,
    String title,
    String subtitle,
    int fadeIn,
    int stay,
    int fadeOut
);

// Send an actionbar message
void EffectUtils.sendActionBar(
    Player player,
    String message
);
```

---

## 5. Advanced Patterns

- **Stacking Effects**: Effects of the same type will overwrite if already active.
- **Particles for Abilities**: Combine with cooldowns/mana for feedback (e.g., crit trail, charge-up, etc.).
- **Sound & Visual Combos**: Trigger multiple effects together for powerful feedback.
    ```java
    EffectUtils.spawnParticles(world, Particle.FLAME, loc, 30, 0.2, 1, 0.2, 0.03);
    EffectUtils.playSound(player, Sound.ITEM_FIRECHARGE_USE, 1, 1.2f);
    ```
- **Randomization**: Add randomness to particle positions/amount for more natural visuals.
- **Titles for Power-Ups**: Use titles to signal ability activation or effects.

---

## 6. Troubleshooting & Notes

- **Particle visibility**: Some particles may not be visible if spawned underground or inside blocks.
- **Sound volume**: Minecraft sound volume is affected by player settings and distance.
- **Potion effects stacking**: If you want to extend an effect rather than overwrite, check if the effect is active first.
- **Server version compatibility**: Particle/effect names may differ between Minecraft versions; check the API docs for your target version.

---

## 7. See Also

- [E | Advanced: Custom Effects in FXItems](https://github.com/Noctify0/FXItems/wiki/E-%7C-Advanced:-Custom-Effects-in-FXItems)
- [K | Utility: ManaUtils](https://github.com/Noctify0/FXItems/wiki/K-%7C-Utility:-ManaUtils)
- [H | Utility: CooldownUtils](https://github.com/Noctify0/FXItems/wiki/H-%7C-Utility:-CooldownUtils)
- [N | Utility: ProjectileUtils](https://github.com/Noctify0/FXItems/wiki/N-%7C-Utility:-ProjectileUtils)

---