# K | Utility: ManaUtils

`ManaUtils` provides a full system for player mana, including spending, setting, checking, and displaying mana values.

---

## 1. initialize(Plugin plugin)

**What it does:**  
Sets up the mana system. Must be called once in your plugin's `onEnable()`.

**Example:**
```java
ManaUtils.initialize(this);
```

---

## 2. useMana(Player player, int amount): boolean

**What it does:**  
Attempts to spend the specified amount of mana. Returns false if not enough mana.

**Example:**
```java
if (!ManaUtils.useMana(player, 10)) {
    player.sendMessage("Not enough mana!");
    return;
}
```

---

## 3. setMana(Player player, int amount)

**What it does:**  
Sets the player's current mana to the given amount.

**Example:**
```java
ManaUtils.setMana(player, 100);
```

---

## 4. getMana(Player player): int

**What it does:**  
Returns the player's current mana.

**Example:**
```java
int mana = ManaUtils.getMana(player);
```

---

## 5. addMana(Player player, int amount)

**What it does:**  
Adds the given amount to the player's mana.

**Example:**
```java
ManaUtils.addMana(player, 5);
```

---

## 6. getMaxMana(Player player): int

**What it does:**  
Returns the player's maximum mana.

**Example:**
```java
int maxMana = ManaUtils.getMaxMana(player);
```

---

## 7. showManaBar(Player player)

**What it does:**  
Displays or updates a mana bar for the player.

**Example:**
```java
ManaUtils.showManaBar(player);
```

---

## Usage Patterns

- Always call `initialize` at startup.
- Use `useMana` in abilities to consume mana.
- Use `showManaBar` after changing mana for instant feedback.
- Adjust `getMaxMana` if you want dynamic maximums (e.g., leveling).

---