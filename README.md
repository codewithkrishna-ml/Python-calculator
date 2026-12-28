# Simple Python Calculator 🧮

A clean, straightforward, and efficient Command Line Interface (CLI) calculator built using Python. This application takes two numeric inputs from the user and instantly calculates and displays all core arithmetic operations in a structured format.

---

## ✨ Key Features

* **Instant Multi-Operation:** Computes Addition, Subtraction, Multiplication, and Division simultaneously upon user input.
* **User-Friendly Interactive Interface:** Displays confirmation of inputs alongside beautifully formatted mathematical expressions (e.g., `5 + 3 = 8`).
* **Lightweight & Fast:** Written in pure Python without using any external libraries, making it run instantly.
* **Basic Input Validation:** Handles invalid numeric input gracefully.
* **Division-by-Zero Handling:** Displays a clear message instead of crashing when the second number is zero.

---

## 🛠️ Code Logic Breakdown

This project showcases fundamental Python scripting capabilities:

* **Dynamic Data Casting:** Converts input strings directly into integer datatypes (`int(input())`) to prepare them for mathematical operations.
* **Input Validation:** Uses `try/except` to ensure the user enters valid numbers.
* **Arithmetic Evaluation:** Uses built-in operators (`+`, `-`, `*`, `/`) for execution.
* **Structured String Formatting:** Leverages f-strings and `print()` statements to dynamically build user-facing results.
* **Safe Division:** Checks whether the second number is zero before performing division.

---

## 📁 Project Structure

```text
🚀 How to Run the Project
git clone https://github.com/your-username/python-basic-calculator.git
cd python-basic-calculator
python main3.py
