# Snake Water Gun Game

A simple command-line Snake Water Gun game built with Python.

## 📌 Project Overview

This project is a basic Python game where the user plays against the computer.

The computer randomly chooses one option:

- Snake
- Water
- Gun

The user enters their choice, and the program determines whether the user wins, loses, or draws based on the game rules.

## 🎮 Game Rules

| User | Computer | Result |
|------|----------|--------|
| Snake | Water | User Wins |
| Water | Snake | User Loses |
| Water | Gun | User Wins |
| Gun | Water | User Loses |
| Gun | Snake | User Wins |
| Snake | Gun | User Loses |
| Same Choice | Same Choice | Draw |

## 🛠️ Technologies Used

- Python
- Random Module
- Functions
- Conditional Statements
- User Input

## ✨ Features

- Computer makes a random choice
- User can choose Snake, Water, or Gun
- Automatically compares both choices
- Displays the user's choice
- Displays the computer's choice
- Shows Win, Lose, or Draw result

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/ahsan-saifi/Snake-Water-Gun-Python.git
```

### 2. Open the project folder

```bash
cd Snake-Water-Gun-Python
```

### 3. Run the Python file

```bash
python main.py
```

## 🎯 Example

```text
Computer's turn: Snake(s), Water (w), Gun (g)

Your turn: Snake(s), Water (w), Gun (g): s

You chose: s
Computer chose: w

You win!
```

## 📚 What I Learned

- Using Python functions
- Using the `random` module
- Working with user input
- Using `if`, `elif`, and `else` conditions
- Implementing game logic
- Displaying results using formatted strings

## 👤 Author

**Ahsan Saifi**

GitHub: https://github.com/ahsan-saifi

## 📄 License

This project is created for learning and practice purposes.
