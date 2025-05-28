# Advanced: Custom Effects in FXItems

You can make your custom items or foods even more exciting by adding advanced effects such as **multiple potion effects**, **playing sounds**, **spawning particles**, or even **triggering world events** when an item is used or consumed.  
This is done inside your custom behavior (Listener) class, using standard Spigot/Bukkit API and FXItems utilities.

---

## Example 1: Adding Multiple Potion Effects

Suppose you want your custom food "Mystic Stew" to grant Strength, Speed, and Night Vision when eaten.

```java
public class MysticStewBehavior implements Listener {
    public MysticStewBehavior(Plugin plugin) {}

    @EventHandler
    public void onEat(PlayerItemConsumeEvent event) {
        if (!CustomItemUtils.isCustomItem(event.getItem(), Material.MUSHROOM_STEW, "§5Mystic Stew")) return;
        Player player = event.getPlayer();
        player.addPotionEffect(new PotionEffect(PotionEffectType.INCREASE_DAMAGE, 20 * 60, 1)); // Strength II for 60s
        player.addPotionEffect(new PotionEffect(PotionEffectType.SPEED, 20 * 60, 2)); // Speed III for 60s
        player.addPotionEffect(new PotionEffect(PotionEffectType.NIGHT_VISION, 20 * 120, 0)); // Night Vision for 2min
    }
}
```

---

## Example 2: Playing Sounds

Play a celebratory sound when a player uses a special item.

```java
public class CelebrationWandBehavior implements Listener {
    public CelebrationWandBehavior(Plugin plugin) {}

    @EventHandler
    public void onUse(PlayerInteractEvent event) {
        if (!CustomItemUtils.isCustomItem(event.getItem(), Material.BLAZE_ROD, "§6Celebration Wand")) return;
        Player player = event.getPlayer();
        player.getWorld().playSound(player.getLocation(), Sound.UI_TOAST_CHALLENGE_COMPLETE, 1.0f, 1.0f);
    }
}
```

---

## Example 3: Spawning Particles

Spawn fireworks and colored particles when the item is used.

```java
public class FireworkStaffBehavior implements Listener {
    public FireworkStaffBehavior(Plugin plugin) {}

    @EventHandler
    public void onUse(PlayerInteractEvent event) {
        if (!CustomItemUtils.isCustomItem(event.getItem(), Material.STICK, "§dFirework Staff")) return;
        Player player = event.getPlayer();
        player.getWorld().spawnParticle(Particle.FIREWORKS_SPARK, player.getLocation().add(0,2,0), 100, 0.5, 1, 0.5, 0.1);
        player.getWorld().playSound(player.getLocation(), Sound.ENTITY_FIREWORK_ROCKET_LAUNCH, 1.0f, 1.2f);
    }
}
```

---

## Example 4: Triggering World Events

Strike lightning and clear weather when a legendary food is eaten.

```java
public class ZeusFruitBehavior implements Listener {
    public ZeusFruitBehavior(Plugin plugin) {}

    @EventHandler
    public void onEat(PlayerItemConsumeEvent event) {
        if (!CustomItemUtils.isCustomItem(event.getItem(), Material.APPLE, "§eZeus Fruit")) return;
        Player player = event.getPlayer();
        player.getWorld().strikeLightningEffect(player.getLocation());
        player.getWorld().setStorm(false);
        player.getWorld().setThundering(false);
        player.sendMessage(ChatColor.GOLD + "The skies clear as Zeus blesses you!");
    }
}
```

---

## Example 5: Combining All Effects

A rare item that grants buffs, plays a sound, spawns particles, and gives a title!

```java
public class UltimateElixirBehavior implements Listener {
    public UltimateElixirBehavior(Plugin plugin) {}

    @EventHandler
    public void onEat(PlayerItemConsumeEvent event) {
        if (!CustomItemUtils.isCustomItem(event.getItem(), Material.POTION, "§bUltimate Elixir")) return;
        Player player = event.getPlayer();
        // Potion Effects
        player.addPotionEffect(new PotionEffect(PotionEffectType.HEALTH_BOOST, 20 * 120, 4));
        player.addPotionEffect(new PotionEffect(PotionEffectType.REGENERATION, 20 * 60, 2));
        player.addPotionEffect(new PotionEffect(PotionEffectType.SPEED, 20 * 60, 3));
        // Sound
        player.getWorld().playSound(player.getLocation(), Sound.ENTITY_ENDER_DRAGON_GROWL, 1.0f, 0.8f);
        // Particles
        player.getWorld().spawnParticle(Particle.TOTEM, player.getLocation(), 50, 1, 1, 1, 0.2);
        // Title
        player.sendTitle("§bUltimate Power!", "You feel unstoppable!", 10, 60, 20);
    }
}
```

---

## How to Register

1. Write your behavior class as shown above.
2. Register it in the appropriate registry:
   - For custom foods:  
     ```java
     FoodRegistry.registerFood(plugin, "UltimateElixir", UltimateElixir.class, UltimateElixirBehavior.class);
     ```
   - For custom items:  
     ```java
     ItemRegistry.registerBehavior(plugin, "FireworkStaff", FireworkStaffBehavior.class);
     ```

---

## Tips

- You can use any Bukkit API to control particles, sounds, weather, world events.
- Always check the item identity with `CustomItemUtils` to avoid unwanted triggers.
- Chain as many effects as you like inside your event handler.

---

**Summary:**  
Advanced effects make your items and foods feel magical and unique. Combine potion effects, sounds, particles, world changes, and more inside your custom behavior classes for maximum impact!

---