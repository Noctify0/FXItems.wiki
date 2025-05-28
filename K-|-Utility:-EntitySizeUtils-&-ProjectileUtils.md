# Utility: EntitySizeUtils & ProjectileUtils

For advanced entity manipulation and custom projectiles.

---

## EntitySizeUtils

Works only if the [EntitySize](https://www.spigotmc.org/resources/entitysize.100779/) plugin is installed.

### `void setSize(Entity entity, float size)`
Sets the entity's visual and collision size multiplier.

**Example:**
```java
EntitySizeUtils.setSize(player, 2.0f); // Double size
```

---

### `void resetSize(Entity entity)`
Resets entity size to default.

### `boolean isEntitySizePluginInstalled()`
Returns true if EntitySize plugin is detected.

---

## ProjectileUtils

### `void createCustomProjectile(...)`
Creates a projectile from a player, with options for:
- Particle trail
- Custom damage
- Custom model (if ModelEngine is installed)
- Knockback, speed, duration, and more

**Recommended: See the class for the full, up-to-date signature!**

**Example:**
```java
ProjectileUtils.createCustomProjectile(
    plugin, player, Particle.FLAME, 6,
    false, false, 1, false, 2.0, 8.0, false,
    EntityType.ARROW, false, "", 60, 0
);
```

---

### `boolean isModelEnginePresent()`
Checks if ModelEngine is available.

---

## Usage Patterns

- Make "giant" mobs or tiny mobs for unique events.
- Launch fireballs, arrows, or even custom model projectiles with special properties.

---

**Next:** [FXItems API (com.noctify.API) & Making Addons](FXItems-API-and-Addons.md)