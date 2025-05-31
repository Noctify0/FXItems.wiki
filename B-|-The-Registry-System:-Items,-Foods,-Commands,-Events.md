# B | The Registry System: Items, Foods, Commands, Events

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Registries in FXItems](#2-registries-in-fxitems)
    - [2.1 Registry Interface](#21-registry-interface)
    - [2.2 RegistryAPI](#22-registryapi)
    - [2.3 Supported Registration Types](#23-supported-registration-types)
- [3. Item Registration](#3-item-registration)
    - [3.1 Detailed API Reference](#31-detailed-api-reference)
    - [3.2 Item Uniqueness, IDs, and Lookup](#32-item-uniqueness-ids-and-lookup)
    - [3.3 Item Recipe Registration](#33-item-recipe-registration)
- [4. Food Registration](#4-food-registration)
    - [4.1 FXFoodDefinition and FXFoodBehavior](#41-fxfooddefinition-and-fxfoodbehavior)
    - [4.2 Food Registration API](#42-food-registration-api)
- [5. Command Registration](#5-command-registration)
    - [5.1 Command Interface](#51-command-interface)
    - [5.2 Registration and Usage](#52-registration-and-usage)
- [6. Event Registration](#6-event-registration)
- [7. Advanced API Patterns](#7-advanced-api-patterns)
- [8. RegistryAPI vs. Static Registration (Migration)](#8-registryapi-vs-static-registration-migration)
- [9. Troubleshooting and Warnings](#9-troubleshooting-and-warnings)
- [10. See Also](#10-see-also)

---

## 1. Overview

FXItems uses a modern, interface-driven **Registry System** to manage all custom content.  
Every major content type—**items**, **foods**, **commands**, **events**—has a unified, extensible registration and lookup mechanism.

This design allows you to:
- Register new content from your own plugin or addon at runtime.
- Access and enumerate all registered content.
- Prevent conflicts and ensure uniqueness.
- Cleanly separate your logic from FXItems’ internal systems.

---

## 2. Registries in FXItems

### 2.1 Registry Interface

At the core is the `Registry` interface (in `com.noctify.API`):

```java
public interface Registry {
    void registerItem(String id, FXItemDefinition def);
    void registerFood(String name, FXFoodDefinition def, FXFoodBehavior behavior);
    void registerCommand(Plugin plugin, String name, Class<? extends CommandExecutor> cmdClass);
    void registerEvent(Plugin plugin, Class<? extends Listener> listenerClass);
    // ... more as needed
}
```

**Key points:**
- Use the `Registry` interface for all registration.
- All registration is explicit: nothing is registered “magically” without your code.

### 2.2 RegistryAPI

`RegistryAPI` is the main implementation of `Registry`:
```java
Registry registry = new RegistryAPI();
```
- Use `RegistryAPI` in your plugin’s `onEnable()` method or wherever you need to register content.
- Addon/plugin developers should always use the interface, not static or direct calls.

### 2.3 Supported Registration Types

- **Items:** Register custom items with all behavior, rarity, and recipes.
- **Foods:** Register custom foods (edible items) with effects and hooks.
- **Commands:** Register custom commands (dynamic at runtime) for your features.
- **Events:** Register custom listeners or event handlers.

---

## 3. Item Registration

### 3.1 Detailed API Reference

#### Registering a Custom Item

```java
void registerItem(String id, FXItemDefinition def);
```

- **id:** Unique string identifier for your item. Use lowercase, no spaces.
- **def:** A fully initialized `FXItemDefinition` object (see [Creating Custom Items](https://github.com/Noctify0/FXItems/wiki/C-%7C-Creating-Custom-Items)).

#### Lookup Methods

- `FXItemDefinition getItemDefinition(String id);`  
  Get the definition for a registered item.

- `ItemStack getCustomItem(String id);`  
  Get an ItemStack for a registered item.

- `Set<String> getItemIds();`  
  List all registered item IDs.

#### Example

```java
Registry registry = new RegistryAPI();
registry.registerItem("mythril_sword", mySwordDefinition);
```

#### Notes

- All items are globally registered. Registering an item with a duplicate ID will overwrite the previous one.
- Recipes and behaviors are linked to the item at registration time.

### 3.2 Item Uniqueness, IDs, and Lookup

- **IDs must be unique** per item. Best practice: prefix with your plugin or project name (e.g., `myplugin_mythril_sword`).
- Items can be looked up by ID anywhere in the API.

### 3.3 Item Recipe Registration

- Recipes are defined in the `FXItemDefinition` object.
- Recipes support both vanilla and custom items as ingredients (matched by display name and material).
- You can update or re-register recipes by re-registering the item.

---

## 4. Food Registration

### 4.1 FXFoodDefinition and FXFoodBehavior

- **FXFoodDefinition:** Describes the food item (material, name, hunger, saturation, etc.).
- **FXFoodBehavior:** Interface for custom food effects and hooks (onEat, onConsume, etc.).

### 4.2 Food Registration API

```java
void registerFood(String name, FXFoodDefinition def, FXFoodBehavior behavior);
```
- **name:** Unique name for your food item.
- **def:** Food definition object.
- **behavior:** Custom effect logic.

#### Example

```java
registry.registerFood(
    "enchanted_apple",
    new FXFoodDefinition(...),
    new EnchantedAppleBehavior()
);
```

- Foods are registered and handled similarly to items, but are intended to be edible and support custom food mechanics.

---

## 5. Command Registration

### 5.1 Command Interface

- Register Bukkit/Spigot commands using your own classes.
- Supported class types: must implement `CommandExecutor`.

### 5.2 Registration and Usage

```java
void registerCommand(Plugin plugin, String name, Class<? extends CommandExecutor> cmdClass);
```
- **plugin:** Your plugin instance.
- **name:** Command name (without `/`).
- **cmdClass:** Your command handler class (must have default constructor).

#### Example

```java
registry.registerCommand(this, "summonitem", SummonItemCommand.class);
```

- Registered commands are available as soon as registered, no plugin reload required.

---

## 6. Event Registration

Register custom listeners for Bukkit events:

```java
void registerEvent(Plugin plugin, Class<? extends Listener> listenerClass);
```

- Register your event listeners dynamically at runtime.
- Useful for registering custom effects, triggers, or integration logic.

---

## 7. Advanced API Patterns

- **Dependency Injection:** You can inject or mock the `Registry` interface for advanced addons.
- **Re-registration:** You can re-register items/foods/commands/events at any time, but IDs must remain unique.
- **Bulk Registration:** Use a loop or auto-registration system (see [Auto-Registration System](https://github.com/Noctify0/FXItems/wiki/S-%7C-Auto-Registration-System)) for large projects.

---

## 8. RegistryAPI vs. Static Registration (Migration)

- **Old versions:** Used static methods like `ItemRegistry.registerItem(...)`.
- **New system:** Use `RegistryAPI` instances.
- **Migration:** See [Migration Guide (v1.1 → v1.2+)](https://github.com/Noctify0/FXItems/wiki/T-%7C-Migration-Guide-(v1.1-%E2%86%92-v1.2%2B)) for details.

---

## 9. Troubleshooting and Warnings

- **Duplicate IDs:** Registering with a duplicate ID will overwrite the old entry (and log a warning).
- **Unregistered items or foods:** Will not be available for crafting, commands, or events.
- **Plugin reloads:** Always re-register items/foods/commands/events on reload or plugin enable.

---

## 10. See Also

- [C | Creating Custom Items](https://github.com/Noctify0/FXItems/wiki/C-%7C-Creating-Custom-Items)
- [D | Creating Custom Foods](https://github.com/Noctify0/FXItems/wiki/D-%7C-Creating-Custom-Foods)
- [S | Auto-Registration System](https://github.com/Noctify0/FXItems/wiki/S-%7C-Auto-Registration-System)
- [Q | FXItems API & Making Addons](https://github.com/Noctify0/FXItems/wiki/Q-%7C-FXItems-API-(com.noctify.API)-&-Making-Addons)
- [T | Migration Guide](https://github.com/Noctify0/FXItems/wiki/T-%7C-Migration-Guide-(v1.1-%E2%86%92-v1.2%2B))

---