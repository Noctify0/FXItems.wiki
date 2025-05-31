# B | The Registry System: Items, Foods, Commands, Events

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. ItemRegistry](#2-itemregistry)
- [3. FoodRegistry](#3-foodregistry)
- [4. CommandRegistry](#4-commandregistry)
- [5. EventRegistry](#5-eventregistry)
- [6. Command Registration and Permissions (v1.2+)](#6-command-registration-and-permissions-v12)
- [7. Sample Implementations](#7-sample-implementations)
- [8. See Also](#8-see-also)

---

## 1. Overview

FXItems uses four core registry classes to manage all custom content:
- **ItemRegistry:** Custom items and their recipes/behaviors.
- **FoodRegistry:** Custom foods, effects, and recipes.
- **CommandRegistry:** Custom player/server commands.
- **EventRegistry:** Bukkit event listeners and handlers.

As of v1.2+, all registration should use the public API (`RegistryAPI`), and supports auto-registration and permission levels for commands.

---

## 2. ItemRegistry

- Registers new items by unique name and definition class.
- Associates item behaviors (custom abilities/event handlers).
- All items can be retrieved and given to players by name.

---

## 3. FoodRegistry

- Registers new foods by name, definition, and optional behavior.
- Handles custom hunger, saturation, potion effects, and recipes.
- Custom food behaviors trigger on consume.

---

## 4. CommandRegistry

- Registers new commands by name and executor class.
- Supports subcommands and tab-completion.
- **v1.2+:** Now supports permission levels for each command.

---

## 5. EventRegistry

- Registers Bukkit Listener classes.
- Used for all custom gameplay events.

---

## 6. Command Registration and Permissions (v1.2+)

You can now specify permission levels when registering commands:

```java
import com.noctify.Main.Registration.PermissionLevel;

// Register as admin-only
registry.registerCommand(plugin, "mycommand", MyCommand.class, PermissionLevel.ADMIN);

// Register as player-accessible (default)
registry.registerCommand(plugin, "mycommand", MyCommand.class);
```

- `PLAYER` (default): All players can use the command.
- `ADMIN`: Only players with `fxitems.owner` permission can use the command.

If you use the legacy method, it defaults to PLAYER.

See also: [Q | FXItems API & Making Addons](https://github.com/Noctify0/FXItems/wiki/Q-%7C-FXItems-API-%28com.noctify.API%29-&-Making-Addons)

---

## 7. Sample Implementations

Below are minimal examples of how to define and register each type of custom content using the Registry API.  
You may place these classes in the appropriate `com.noctify.Custom` subpackage for auto-registration, or register them manually as shown.

### 7.1 Custom Item

```java
// com.noctify.Custom.ItemAttributes.MySwordDefinition.java

import com.noctify.Main.Registration.FXItemDefinition;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.meta.ItemMeta;

public class MySwordDefinition implements FXItemDefinition {
    @Override
    public ItemStack createItem() {
        ItemStack item = new ItemStack(Material.DIAMOND_SWORD);
        ItemMeta meta = item.getItemMeta();
        if (meta != null) {
            meta.setDisplayName("§bMy Custom Sword");
            item.setItemMeta(meta);
        }
        return item;
    }
}
```

**Register:**

```java
registry.registerItem("my_sword", new MySwordDefinition());
```

---

### 7.2 Custom Food

```java
// com.noctify.Custom.Foods.MyAppleDefinition.java

import com.noctify.Main.Registration.FXFoodDefinition;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.meta.ItemMeta;
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;
import java.util.Collections;
import java.util.List;

public class MyAppleDefinition implements FXFoodDefinition {
    @Override
    public ItemStack createItem() {
        ItemStack food = new ItemStack(Material.APPLE);
        ItemMeta meta = food.getItemMeta();
        if (meta != null) {
            meta.setDisplayName("§6Golden Custom Apple");
            food.setItemMeta(meta);
        }
        return food;
    }
    @Override
    public int getHungerPoints() { return 8; }
    @Override
    public float getSaturationPoints() { return 4.8f; }
    @Override
    public List<PotionEffect> getEffects() {
        return Collections.singletonList(new PotionEffect(PotionEffectType.REGENERATION, 200, 1));
    }
}
```

**Register:**

```java
registry.registerFood("my_apple", new MyAppleDefinition(), null); // or provide a custom behavior
```

---

### 7.3 Custom Item Behavior

```java
// com.noctify.Custom.ItemBehavior.MySwordBehavior.java

import org.bukkit.event.Listener;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerInteractEvent;
import org.bukkit.entity.Player;

public class MySwordBehavior implements Listener {
    @EventHandler
    public void onRightClick(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        player.sendMessage("You swung the custom sword!");
    }
}
```

**Register (after item):**

```java
registry.registerEvent(plugin, MySwordBehavior.class);
```
- Or, if using a behavior system, associate with the item in your item registration.

---

### 7.4 Custom Food Behavior

```java
// com.noctify.Custom.OtherBehaviors.MyAppleBehavior.java

import org.bukkit.entity.Player;
import org.bukkit.event.Listener;
import java.util.function.Consumer;

public class MyAppleBehavior implements Listener, Consumer<Player> {
    @Override
    public void accept(Player player) {
        player.sendMessage("You ate the custom apple and feel powerful!");
    }
}
```

**Register (with food):**

```java
registry.registerFood("my_apple", new MyAppleDefinition(), new MyAppleBehavior());
```

---

### 7.5 Custom Command

```java
// com.noctify.Custom.Commands.MyCommand.java

import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;

public class MyCommand implements CommandExecutor {
    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (sender instanceof Player player) {
            player.sendMessage("MyCommand executed!");
        }
        return true;
    }
}
```

**Register:**

```java
import com.noctify.Main.Registration.PermissionLevel;
// Player command (default)
registry.registerCommand(plugin, "mycommand", MyCommand.class);
// Admin-only command
registry.registerCommand(plugin, "adminonly", MyCommand.class, PermissionLevel.ADMIN);
```

---

### 7.6 Custom Event Listener

```java
// com.noctify.Custom.Events.MyJoinListener.java

import org.bukkit.event.Listener;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerJoinEvent;

public class MyJoinListener implements Listener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welcome to the server with FXItems!");
    }
}
```

**Register:**

```java
registry.registerEvent(plugin, MyJoinListener.class);
```

---

## 8. See Also

- [Q | FXItems API & Making Addons](https://github.com/Noctify0/FXItems/wiki/Q-%7C-FXItems-API-%28com.noctify.API%29-&-Making-Addons)
- [S | Auto-Registration System](https://github.com/Noctify0/FXItems/wiki/S-%7C-Auto-Registration-System)