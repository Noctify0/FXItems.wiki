# B | The Registry System: Items, Foods, Commands, Events

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. ItemRegistry](#2-itemregistry)
- [3. FoodRegistry](#3-foodregistry)
- [4. CommandRegistry](#4-commandregistry)
- [5. EventRegistry](#5-eventregistry)
- [6. Command Registration and Permissions (v1.2+)](#6-command-registration-and-permissions-v12)
- [7. See Also](#7-see-also)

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

## 7. See Also

- [Q | FXItems API & Making Addons](https://github.com/Noctify0/FXItems/wiki/Q-%7C-FXItems-API-%28com.noctify.API%29-&-Making-Addons)
- [S | Auto-Registration System](https://github.com/Noctify0/FXItems/wiki/S-%7C-Auto-Registration-System)