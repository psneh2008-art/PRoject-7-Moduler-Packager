# 🧩 Moduler & Packager (Multi-Utility Toolkit)

### 📘 Overview
This project is a **Python-based Multi-Utility Toolkit** that demonstrates the power of **modular programming** in Python.  
It integrates **multiple built-in modules** (`datetime`, `time`, `math`, `random`, `uuid`) and **custom functionalities** to perform a wide range of operations such as:
- Date and time calculations
- Mathematical computations
- Random data generation
- Unique identifier creation (UUID)
- File management
- Dynamic module exploration

---

### 🎯 Objective
- **Explore Built-in Modules:** Learn practical applications of `datetime`, `time`, `math`, `random`, and `uuid`.
- **Modular Programming:** Implement reusable code blocks using custom functions.
- **Dynamic Exploration:** Use Python’s `dir()` to explore module attributes.
- **Script Organization:** Demonstrate the use of `__name__` and `__main__` paradigms.

---

### ⚙️ Functional Requirements

#### 🕒 Datetime and Time Module
- Display current date and time.
- Calculate difference between two dates or times.
- Format dates using `strftime`.
- Implement stopwatch and countdown timer.

#### 🔢 Math Module
- Perform arithmetic and advanced operations (factorial, trigonometry, logarithms).
- Solve real-world problems like compound interest and area of geometric shapes.

#### 🎲 Random Module
- Generate random numbers, lists, passwords, and OTPs.
- Simulate random sampling.

#### 🆔 UUID Module
- Generate unique identifiers using `UUID4`.

#### 📁 File Operations (Custom Module)
- Create, read, write, and append to text files.
- Demonstrate Python file handling.

#### 🧭 Dynamic Module Exploration
- Explore built-in or custom module attributes dynamically using `dir()`.

---

### 🧱 Project Structure

```
multi_utility_toolkit.py
README.md
```

All code is written in a **single file** (`multi_utility_toolkit.py`) for easy execution.

---

### 🧩 Menu Options

```
===============================
Welcome to Multi-Utility Toolkit
===============================
1. Datetime and Time Operations
2. Mathematical Operations
3. Random Data Generation
4. Generate Unique Identifiers (UUID)
5. File Operations
6. Explore Module Attributes (dir())
7. Exit
===============================
```

---

### 💻 Example Console Interaction

#### Datetime Operations
```
Enter your choice: 1
Current Date and Time: 2025-01-04 10:15:30
Enter the first date (YYYY-MM-DD): 2024-12-25
Enter the second date (YYYY-MM-DD): 2025-01-04
Difference: 10 days
```

#### Math Operations
```
Enter your choice: 2
Enter a number: 5
Factorial: 120
```

#### Random Data
```
Enter your choice: 3
Enter password length: 8
Generated Password: Kd8@qzP!
```

#### UUID Generation
```
Generated UUID: f47ac10b-58cc-4372-a567-0e02b2c3d479
```

#### File Operations
```
File created successfully!
Data written successfully!
File Content:
This is a sample file.
```

#### Dynamic Exploration
```
Enter module name to explore: math
Available Attributes in math module:
['acos', 'asin', 'atan', 'ceil', 'cos', 'sin', 'sqrt', ...]
```

---

### 🧾 Project Deliverables
1. Python source code with a **menu-driven interface**.
2. Demonstration of Python’s **modular structure**.
3. Example outputs (logs, calculations, UUIDs, etc.).

---

### 🧠 Evaluation Criteria
| Criteria | Description |
|-----------|--------------|
| **Functionality** | All modules perform as described. |
| **Code Structure** | Effective use of modular programming and the `__main__` paradigm. |
| **Documentation** | Clean code with comments and this README. |
| **Innovation** | Application of Python modules in real-world utility scenarios. |

---

### 🧰 How to Run
1. Install Python 3.8 or above.  
2. Save the file as `multi_utility_toolkit.py`.  
3. Run in terminal or IDLE:
   ```bash
   python multi_utility_toolkit.py
   ```

---

### 🧠 Example Use Case
A small business can use this toolkit to:
- Calculate working hours using the time module.
- Generate random passwords for their employees.
- Assign unique invoice IDs using the UUID module.
- Store logs in files via the file operations module.
- Explore built-in modules dynamically for learning purposes.

---

### 👩‍💻 Author
**Sneha Patel**  
🎓 Python Modular Programming Project – *Moduler & Packager Toolkit*

---

### 🏁 License
This project is open for educational and learning purposes.  
Feel free to modify or extend the toolkit.

---
