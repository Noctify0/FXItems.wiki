# O | Utility: GammaUtils

`GammaUtils` is a special utility primarily used as a CommandExecutor, not as a static utility class.  
It is designed for adjusting player's gamma/brightness settings via commands.

---

## 1. Using GammaUtils

**What it does:**  
Provides a command that can be registered to let players adjust their gamma (brightness).

**Example:**  
In your command registry:
```java
registerCommand(plugin, "gamma", GammaUtils.class);
```

There are no static utility methods for direct use—use it as a command handler only.

---

## Usage Patterns

- Grant players access to a `/gamma` command for visual adjustments.
- Only register if you want this feature on your server.

---