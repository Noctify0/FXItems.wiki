# The Registry System: Items, Foods, Commands, Events

The registry system is the backbone of FXItems. It allows you to register and manage all custom content in a clean, modular way.

## Core Registries

### ItemRegistry

- Registers custom items and their recipes.
- Stores item classes, recipes, and associated behaviors.

### FoodRegistry

- Registers custom foods with hunger, saturation, effects, and crafting recipes.
- Allows you to add custom behaviors when a food is consumed.

### CommandRegistry

- Registers custom commands, their executors, and tab completers.
- Supports subcommands and argument parsing.

### EventRegistry

- Registers custom event listeners (implementing `Listener`).

---

## How Are Registries Created?

Each registry is implemented as a class with static registration methods. On plugin startup, each registry’s `initialize` method is called, and you add registration lines for your content:

```java
// In ItemRegistry.java
public static void initialize(Plugin plugin) {
    registerItem("MySword", MySword.class);
    addRecipe(plugin, MySword.class);
    registerBehavior(plugin, "MySword", MySwordBehavior.class);
}
```

All you need to do is:
- Implement your item, food, command, or event as a new Java class.
- Register it in the appropriate registry's `initialize` method.

---

## How to Register

**Custom Item Example:**
```java
registerItem("MagicWand", MagicWand.class);
addRecipe(plugin, MagicWand.class);
registerBehavior(plugin, "MagicWand", MagicWandBehavior.class);
```

**Custom Food Example:**
```java
registerFood(plugin, "MagicApple", MagicApple.class, null);
```

**Custom Command Example:**
```java
registerCommand(plugin, "mycommand", MyCommand.class);
```

**Custom Event Example:**
```java
registerEvent(plugin, "SomeEventListener");
```

---

Next: [Creating Custom Items](Creating-Custom-Items)