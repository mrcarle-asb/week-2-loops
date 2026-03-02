# Week 2: Loops

This week you'll complete 5 problems that use **loops** (`for` and `while`), along with strings, lists, and dictionaries.

## Learning Resources

Don't know about loops yet? CS50 has you covered with multiple ways to learn:

### Full Lecture (1 hour)
**Watch the complete Week 2 lecture:**
https://www.youtube.com/watch?v=MztLZWibctI

### Read the Notes
**Skim the prepared notes if you prefer reading:**
https://cs50.harvard.edu/python/notes/2/

### Short Videos (5-10 minutes each)
**Watch specific topics:**
- **Loops:** https://cs50.harvard.edu/python/shorts/loops/
- **Lists:** https://cs50.harvard.edu/python/shorts/lists/

### Jump Right In
**Or just figure stuff out as you go!** The problem descriptions will guide you.

---

## Assignment Overview

Complete **ALL** of the following problems from CS50P Week 2:

1. **camelCase** - Convert variable names from camelCase to snake_case
2. **Coke Machine** - Simulate a vending machine that accepts coins
3. **Just setting up my twttr** - Remove vowels from text
4. **Vanity Plates** - Validate license plate strings
5. **Nutrition Facts** - Look up calorie counts for fruits

---

## Problem 1: camelCase
📁 `camel/camel.py`
🔗 https://cs50.harvard.edu/python/psets/2/camel/

In some programming languages, variable names use **camelCase** (e.g., `firstName`). In Python, we prefer **snake_case** (e.g., `first_name`).

Implement a program that prompts the user for a variable name in camelCase and outputs the corresponding snake_case name.

**Examples:**

| Input | Output |
|-------|--------|
| `name` | `name` |
| `firstName` | `first_name` |
| `preferredFirstName` | `preferred_first_name` |

**Hints:**
- You can loop through each character in a string with `for c in s:`
- Check if a character is uppercase with `.isupper()`

---

## Problem 2: Coke Machine
📁 `coke/coke.py`
🔗 https://cs50.harvard.edu/python/psets/2/coke/

A bottle of Coke costs 50 cents, and the machine only accepts coins: **25¢**, **10¢**, and **5¢**.

Implement a program that:
- Repeatedly prompts `Insert Coin:` until the user has inserted at least 50 cents
- After each coin, prints `Amount Due: X` (where X is the remaining amount)
- Ignores coins that aren't 25, 10, or 5
- When enough money is inserted, prints `Change Owed: X`

**Example session:**
```
Amount Due: 50
Insert Coin: 25
Amount Due: 25
Insert Coin: 25
Change Owed: 0
```

**Another example:**
```
Amount Due: 50
Insert Coin: 25
Amount Due: 25
Insert Coin: 10
Amount Due: 15
Insert Coin: 25
Change Owed: 10
```

---

## Problem 3: Just setting up my twttr
📁 `twttr/twttr.py`
🔗 https://cs50.harvard.edu/python/psets/2/twttr/

When Twitter launched, it was called **twttr** (no vowels!). Implement a program that prompts the user for a string and outputs that same string with all vowels (A, E, I, O, U) removed — both uppercase and lowercase.

**Examples:**

| Input | Output |
|-------|--------|
| `Twitter` | `Twttr` |
| `What's your name?` | `Wht's yr nm?` |
| `CS50` | `CS50` |

**Hint:** You can build a new string character by character: `for c in s: print(c, end="")`

---

## Problem 4: Vanity Plates
📁 `plates/plates.py`
🔗 https://cs50.harvard.edu/python/psets/2/plates/

In Massachusetts, vanity license plates have specific rules. Implement a program that prompts the user for a plate and outputs `Valid` or `Invalid`.

**Rules — ALL must be satisfied:**
1. Must be between **2 and 6 characters** (letters or numbers only)
2. Must **start with at least two letters**
3. Numbers can only appear **at the end** (no letters after a number)
4. The **first number cannot be `0`**
5. **No periods, spaces, or punctuation**

### Getting Started

This problem asks you to check **many rules at once**. The trick is to check them **one at a time**. Here's the structure with Rule 1 already done for you:

```python
def main():
    plate = input("Plate: ")
    if is_valid(plate):
        print("Valid")
    else:
        print("Invalid")

def is_valid(s):
    # Rule 1: must be between 2 and 6 characters
    if len(s) < 2 or len(s) > 6:
        return False

    # TODO: Rule 2 - must start with at least two letters
    # Hint: s[0].isalpha() checks if the first character is a letter

    # TODO: Rule 3 - numbers can only be at the end
    # Hint: loop through the string, and once you see a digit,
    #        every character after it should also be a digit

    # TODO: Rule 4 - first number cannot be '0'

    # TODO: Rule 5 - no periods, spaces, or punctuation
    # Hint: s.isalnum() checks if the whole string is letters and numbers

    # If we got here, all checks passed!
    return True

main()
```

### How the pattern works

Look at Rule 1 carefully:
```python
if len(s) < 2 or len(s) > 6:
    return False
```

This says: *"If this rule is broken, stop immediately and return `False`."*

Every rule follows the same pattern:
```python
if [something is wrong]:
    return False
```

If the code makes it past ALL the checks without returning `False`, the plate is valid — so we `return True` at the end.

### Test as you go

Try adding one rule at a time and testing:
```
$ python plates.py
Plate: H
Invalid          ← Rule 1 catches this (too short)

$ python plates.py
Plate: CS50
Valid             ← passes Rule 1... but you'll need more rules!
```

**Examples to test against when you're done:**

| Input | Output | Why |
|-------|--------|-----|
| `CS50` | `Valid` | Starts with 2 letters, numbers at end |
| `CS05` | `Invalid` | First number is 0 |
| `CS50P` | `Invalid` | Letter after a number |
| `PI3.14` | `Invalid` | Contains a period |
| `H` | `Invalid` | Too short |
| `OUTATIME` | `Invalid` | Too long (>6 characters) |

---

## Problem 5: Nutrition Facts
📁 `nutrition/nutrition.py`
🔗 https://cs50.harvard.edu/python/psets/2/nutrition/

The FDA publishes calorie counts for common fruits. Implement a program that prompts the user for a fruit and outputs its calories. If the input isn't a recognized fruit, output nothing.

**Use a dictionary** to store the data (not a giant if/elif chain). Input should be **case-insensitive**.

**Some example fruits and their calories:**

| Fruit | Calories |
|-------|----------|
| Apple | 130 |
| Avocado | 50 |
| Banana | 110 |
| Cantaloupe | 50 |
| Grapefruit | 60 |
| Grapes | 90 |
| Honeydew Melon | 50 |
| Kiwifruit | 90 |
| Lemon | 15 |
| Lime | 20 |
| Nectarine | 60 |
| Orange | 80 |
| Peach | 60 |
| Pear | 100 |
| Pineapple | 50 |
| Plums | 70 |
| Strawberries | 50 |
| Sweet Cherries | 100 |
| Tangerine | 50 |
| Watermelon | 80 |

**Example:** Input `Apple` → Output `Calories: 130`
**Example:** Input `Tomato` → (no output)

---

## Testing Your Code

Before submitting, test each problem with `check50`:
```bash
check50 --local cs50/problems/2024/python/camel
check50 --local cs50/problems/2024/python/coke
check50 --local cs50/problems/2024/python/twttr
check50 --local cs50/problems/2024/python/plates
check50 --local cs50/problems/2024/python/nutrition
```

---

## Saving Your Work

After completing each problem:

1. Click the **Source Control** icon (left sidebar)
2. Stage your changes (click the **+** button)
3. Type a commit message (e.g., "Complete camel case")
4. Click **Commit**
5. Click **Sync Changes**

**Do this after each problem so your work is saved!**

---

## Submission

When you've completed all five problems:
- Make sure all files are committed and synced
- Your work will be automatically recorded

---

## Getting Help

- Review the problem specifications at the CS50 links above
- Watch the lecture or shorts if you're stuck on concepts
- Test your code with different inputs
- Ask for help if needed!
