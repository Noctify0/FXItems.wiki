# B | The Registry System: Items, Foods, Commands, Events

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. The Registry API](#2-the-registry-api)
- [3. Registering Items](#3-registering-items)
    - [3.1. FXItemDefinition: Every Option Detailed](#31-fxitemdefinition-every-option-detailed)
    - [3.2. Registering a Custom Item](#32-registering-a-custom-item)
    - [3.3. Example: Full Item Registration](#33-example-full-item-registration)
    - [3.4. Registering Items via Auto-Registration](#34-registering-items-via-auto-registration)
- [4. Registering Foods](#4-registering-foods)
    - [4.1. FXFoodDefinition: Every Option Detailed](#41-fxfooddefinition-every-option-detailed)
    - [4.2. FXFoodBehavior](#42-fxfoodbehavior)
    - [4.3. Registering a Custom Food](#43-registering-a-custom-food)
    - [4.4. Example: Full Food Registration](#44-example-full-food-registration)
- [5. Registering Commands](#5-registering-commands)
- [6. Registering Events](#6-registering-events)
- [7. Advanced Notes & Tips](#7-advanced-notes--tips)

---

## 1. Overview

All registration in FXItems is done through the **Registry API**. You can register:
- Custom items (with all behavior, rarity, and recipes)
- Custom foods (with advanced food effects and visuals)
- Commands (for your plugin/addon)
- Event Listeners

The Registry API is interface-based, so you should always use the `Registry` interface (typically via the `RegistryAPI` implementation).

---

## 2. The Registry API

All registration is done via an instance of `Registry`:
```java
import com.noctify.API.Registry;
import com.noctify.API.RegistryAPI;

Registry registry = new RegistryAPI();
```

### Core Methods

```java
// Register an item (see below for full details)
void registerItem(String id, FXItemDefinition def);

// Register a food
void registerFood(String name, FXFoodDefinition def, FXFoodBehavior behavior);

// Register a command
void registerCommand(Plugin plugin, String name, Class<? extends CommandExecutor> cmdClass);

// Register a Bukkit event listener
void registerEvent(Plugin plugin, Class<? extends Listener> listenerClass);
```

---

## 3. Registering Items

### 3.1. FXItemDefinition: Every Option Detailed

**FXItemDefinition** is where you define every aspect of your custom item.

#### Constructor

```java
public FXItemDefinition(
    String id,
    String displayName,
    Material material,
    Rarity rarity,
    FXItemBehavior behavior,
    Integer customModelData,
    boolean oneTimeCraft,
    boolean unbreakable,
    boolean hideFlags,
    List<String> lore,
    FXItemRecipe recipe
)
```

#### Options Explained

| Parameter          | Type                | Required | Description |
|--------------------|---------------------|----------|-------------|
| id                 | String              | Yes      | Unique identifier (lowercase, no spaces recommended). |
| displayName        | String              | Yes      | Name shown in-game (supports color codes, e.g. `§6Legendary Sword`). |
| material           | Material            | Yes      | Base Minecraft item type (e.g., `Material.DIAMOND_SWORD`). |
| rarity             | Rarity              | No       | Rarity enum (`COMMON`, `RARE`, etc.). Appends a colored line to lore. |
| behavior           | FXItemBehavior      | No       | Custom logic for the item (right/left click, on attack, passive, etc.). |
| customModelData    | Integer (nullable)  | No       | Resource pack custom model index. |
| oneTimeCraft       | boolean             | No       | If true, can only be crafted once per player/server. |
| unbreakable        | boolean             | No       | If true, disables durability loss. |
| hideFlags          | boolean             | No       | If true, hides vanilla attribute flags (cleaner tooltip). |
| lore               | List<String>        | No       | Tooltip lore, supports color codes. |
| recipe             | FXItemRecipe        | No       | Crafting recipe for the item (shaped/shapeless, custom/vanilla ingredients). |

#### FXItemRecipe Options

```java
public FXItemRecipe(
    List<ItemStack> ingredients,  // 9 items, order: left-to-right, top-to-bottom
    boolean shaped,
    int outputAmount,
    boolean enabled
)
```
- **ingredients:** List of 9 ItemStacks; use `Material.AIR` for empty slots.
- **shaped:** true = shaped recipe, false = shapeless.
- **outputAmount:** Items produced per craft.
- **enabled:** Enables/disables the recipe.

#### Rarity

- Enum values: `COMMON`, `UNCOMMON`, `RARE`, `EPIC`, `LEGENDARY`
- Display names are set in `RarityLang.yml`.

#### Behavior (FXItemBehavior)

- Interface for custom logic. Implement methods like `onRightClick`, `onAttack`, `onPassive`, etc.

---

### 3.2. Registering a Custom Item

**Manual Registration:**

```java
Registry registry = new RegistryAPI();
registry.registerItem("mythril_sword", mythrilSwordDefinition);
```

- Register in your plugin's `onEnable()` or an initialization method.

**All fields should be filled for clarity, but only `id`, `displayName`, and `material` are required**  
(others can be set to `null` or left as default/false).

---

### 3.3. Example: Full Item Registration

```java
FXItemDefinition mythrilSword = new FXItemDefinition(
    "mythril_sword",
    "§bMythril Sword",
    Material.DIAMOND_SWORD,
    Rarity.RARE,                   // rarity
    new MythrilSwordBehavior(),    // behavior (implements FXItemBehavior)
    5,                             // customModelData
    false,                         // oneTimeCraft
    true,                          // unbreakable
    true,                          // hideFlags
    Arrays.asList(
        "§7A sword forged from mythril.",
        "",
        "§fRight Click: Shoots a beam!"
    ),
    new FXItemRecipe(
        Arrays.asList( // 9 slots, left-to-right, top-to-bottom
            new ItemStack(Material.AIR),
            new ItemStack(Material.DIAMOND),
            new ItemStack(Material.AIR),
            new ItemStack(Material.IRON_BLOCK),
            new ItemStack(Material.STICK),
            new ItemStack(Material.IRON_BLOCK),
            new ItemStack(Material.AIR),
            new ItemStack(Material.STICK),
            new ItemStack(Material.AIR)
        ),
        true, // shaped
        1,    // outputAmount
        true  // enabled
    )
);

Registry registry = new RegistryAPI();
registry.registerItem("mythril_sword", mythrilSword);
```

---

### 3.4. Registering Items via Auto-Registration

**Auto-registration** lets you have zero registration boilerplate—just annotate your class and call the registrar.

#### Annotate Your Behavior

```java
@AutoRegister
public class MythrilSwordBehavior implements FXItemBehavior {
    // ...implement hooks...
}
```

#### Call the Auto-Registrar

```java
@Override
public void onEnable() {
    BehaviorAutoRegistrar.registerAll(this, "your.base.package");
}
```
- All annotated behaviors in the package are discovered and registered.

---

## 4. Registering Foods

### 4.1. FXFoodDefinition: Every Option Detailed

**FXFoodDefinition** describes the edible item.

```java
public FXFoodDefinition(
    String id,
    String displayName,
    Material material,
    int hunger,                // hunger value restored
    float saturation,          // saturation modifier
    boolean alwaysEdible,      // can be eaten even when full
    Integer customModelData,   // optional
    List<String> lore
)
```
| Parameter        | Description                                        |
|------------------|----------------------------------------------------|
| id               | Unique identifier                                  |
| displayName      | Item name in-game                                  |
| material         | Base material (e.g. APPLE, BREAD)                  |
| hunger           | How many hunger bars restored                      |
| saturation       | How much saturation given                          |
| alwaysEdible     | Can be eaten at full hunger                        |
| customModelData  | Resource pack custom model                         |
| lore             | Tooltip lore                                       |

### 4.2. FXFoodBehavior

Interface for food effects:
```java
public interface FXFoodBehavior {
    void onEat(Player player, ItemStack food, FXFoodDefinition def);
    // ...additional methods as needed
}
```
Implement custom healing, potion effects, messages, etc.

### 4.3. Registering a Custom Food

```java
registry.registerFood(
    "enchanted_apple",
    new FXFoodDefinition(
        "enchanted_apple",
        "§dEnchanted Apple",
        Material.APPLE,
        8,  // hunger
        12.8f, // saturation
        true, // alwaysEdible
        2, // customModelData
        Arrays.asList("§7A magical apple.", "§bRestores health!")
    ),
    new EnchantedAppleBehavior()
);
```

### 4.4. Example: Full Food Registration

```java
public class EnchantedAppleBehavior implements FXFoodBehavior {
    @Override
    public void onEat(Player player, ItemStack food, FXFoodDefinition def) {
        player.addPotionEffect(new PotionEffect(PotionEffectType.REGENERATION, 100, 2));
        player.sendMessage("§dYou feel renewed!");
    }
}
```

---

## 5. Registering Commands

Register Bukkit/Spigot commands dynamically:

```java
registry.registerCommand(
    this, // Plugin instance
    "givemythril", // command name
    GiveMythrilCommand.class // must implement CommandExecutor
);
```

Your command class:
```java
public class GiveMythrilCommand implements CommandExecutor {
    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        // Command logic here
        return true;
    }
}
```

---

## 6. Registering Events

Register Bukkit event listeners (for triggers, abilities, etc):
```java
registry.registerEvent(
    this, // Plugin
    MyCustomListener.class // implements Listener
);
```
Your listener:
```java
public class MyCustomListener implements Listener {
    @EventHandler
    public void onPlayerJump(PlayerJumpEvent event) {
        // Custom logic
    }
}
```

---

## 7. Advanced Notes & Tips

- **IDs must be unique** across all registered items/foods.
- **Re-registering** an ID will overwrite the old entry.
- Recipes can use **custom items as ingredients** (must match by display name and material).
- Use `@AutoRegister` and `BehaviorAutoRegistrar` for minimal boilerplate in big projects.
- All registered content is available to the plugin as soon as it is registered—no reload required.

---

**See also:**
- [C | Creating Custom Items](https://github.com/Noctify0/FXItems/wiki/C-%7C-Creating-Custom-Items)
- [D | Creating Custom Foods](https://github.com/Noctify0/FXItems/wiki/D-%7C-Creating-Custom-Foods)
- [S | Auto-Registration System](https://github.com/Noctify0/FXItems/wiki/S-%7C-Auto-Registration-System)