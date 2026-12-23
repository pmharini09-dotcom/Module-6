# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program

<img width="569" height="598" alt="image" src="https://github.com/user-attachments/assets/f6201bc8-4ced-4476-b672-83efb55b16c6" />

## Output

<img width="273" height="147" alt="image" src="https://github.com/user-attachments/assets/0cbd5dc1-d2a3-442d-b294-b7cfe8eae47e" />

## Result

Thus, the Python program to demonstrate polymorphism using the Beans and Mango classes and a generic function was written and executed successfully, and the output was verified.
