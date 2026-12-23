# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program

<img width="881" height="642" alt="image" src="https://github.com/user-attachments/assets/1f3bee41-5e50-4265-82df-9baff0ac4b5b" />

## Output

<img width="475" height="96" alt="image" src="https://github.com/user-attachments/assets/98198a11-dc4b-4975-a539-3fcf81bb309c" />

## Result

Thus, the Python program to create an abstract class Shape and implement calculate_area in the Rectangle and Circle subclasses was written and executed successfully, and the output was verified.
