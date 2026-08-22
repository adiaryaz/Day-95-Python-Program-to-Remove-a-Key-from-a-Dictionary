# Day-95-Remove-Key-From-Dictionary

Day 95/100 - Python Program to Remove a Key from a Dictionary

## 📝 Description

This program demonstrates how to safely modify a Python dictionary by deleting a specific key-value pair based on user input.

The core logic is efficiently handled within the `remove_key_from_dict(dictionary, key_to_remove)` function. Attempting to delete a key that does not exist in a dictionary will throw a fatal `KeyError`. To prevent this, the script first implements a safety check using the membership operator: `if key_to_remove in dictionary:`.

If the key is found, the program uses the `del` keyword (`del dictionary[key_to_remove]`) to instantly remove the key and its associated value from memory, and prints a success message. If the key is not found, it falls back to an `else` block to inform the user that the target key does not exist. The driver code initializes a predefined dictionary, asks the user which key to delete, executes the function, and prints the updated dictionary to the console.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** A predefined dictionary containing initial key-value pairs.


* **Input 2:** A string of text representing the `key`, provided by the user via the terminal prompt.



### Output:

* A status message stating either success or failure in finding the key.


* A formatted string stating: "Updated Dictionary: [updated_dict]".



### Rules:

1. The program must initialize a hardcoded dictionary (`my_dict`).


2. The removal logic must be encapsulated in a function named `remove_key_from_dict(dictionary, key_to_remove)`.


3. The function must check if the key exists using the `in` operator before attempting deletion.


4. The function must utilize the `del` statement to remove the key-value pair.


5. The function must return the modified dictionary back to the driver code.



---

## 💡 Examples

### Example 1 (Successful Deletion)

**Input:**

```text
age

```

**Output:**

```text
Original Dictionary: {'name': 'Max', 'age': 25, 'city': 'UK'}
Key 'age' has been removed.
Updated Dictionary: {'name': 'Max', 'city': 'UK'}

```

**Explanation:** The program searches for the key "age". Because it exists in the dictionary, the `in` condition evaluates to `True`, the `del` command executes successfully, and the integer `25` is wiped out alongside its key.

### Example 2 (Key Not Found)

**Input:**

```text
country

```

**Output:**

```text
Original Dictionary: {'name': 'Max', 'age': 25, 'city': 'UK'}
Key 'country' not found in the dictionary.
Updated Dictionary: {'name': 'Max', 'age': 25, 'city': 'UK'}

```

**Explanation:** The target key "country" does not exist. The membership check evaluates to `False`, bypassing the `del` statement entirely to prevent a runtime crash. The dictionary remains completely unchanged.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script as "Day 95.py").

```bash
git clone https://github.com/adiaryaz/Day-95-Remove-Key-From-Dictionary.git
cd remove-key-from-dictionary

```

2. **Run the program**:

```bash
python "Day 95.py"

```

Enter a key name when prompted to see how Python safely scrubs specific data points out of an active dictionary!
