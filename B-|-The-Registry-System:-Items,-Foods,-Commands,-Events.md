# B | The Registry System: Items, Foods, Commands, Events

## Introduction

FXItems uses a **Registry system** to manage all custom content.  
This system is now interface-based for maximum flexibility!

## Core Concepts

- **Registry Interface:**  
  Exposes all registration methods for items, foods, commands, and events.
- **RegistryAPI:**  
  Default implementation that interacts with the plugin’s internal registries.
- **Utils Interface & UtilsAPI:**  
  All utility functions (cooldowns, mana, effects, etc.) are accessed through these.

## Example — Getting a Registry Instance

```java
import com.noctify.API.Registry;
import com.noctify.API.RegistryAPI;

Registry registry = new RegistryAPI();
```

## Registering Content

- **Items:** `registry.registerItem(String id, FXItemDefinition def);`
- **Foods:** `registry.registerFood(String name, FXFoodDefinition, FXFoodBehavior);`
- **Commands:** `registry.registerCommand(Plugin, "cmd", MyCommandClass.class);`
- **Events:** `registry.registerEvent(Plugin, MyListener.class);`

## Why Interfaces?

- Supports dependency injection, easier unit testing, and extensibility.
- Enables plugin authors to provide alternative implementations if needed.

---

See [Creating Custom Items](https://github.com/Noctify0/FXItems/wiki/C-%7C-Creating-Custom-Items) for a full item registration example.