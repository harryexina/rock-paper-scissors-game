# Rock, Paper, Scissors (Python)

A clean, efficient, and interactive console-based implementation of the classic game "Rock, Paper, Scissors," played against the computer.

## 📝 About the Project

This is a Python script that allows a user to play against a randomized computer opponent. The project focuses on **efficient game logic** and **data structure optimization** rather than using long chains of conditional statements.

## 🧠 Key Logic & Features

### 1. Data Mapping (Input Normalization)
Instead of writing multiple checks for user input (e.g., checking for "rock", "Rock", "0"), the code uses a **Dictionary** to map various inputs to a standardized integer:
```python
mapping = {"rock": 0, "paper": 1, "scissors": 2, "0": 0, "1": 1, ...}
```

This acts as a "translator," instantly converting user text into the numbers needed for the game logic.

2. Modulo Arithmetic for Win Conditions
Rather than using 9 different if/else statements to check every combination of winner/loser, this project uses Modulo Arithmetic to determine the winner in a single line of code:
```python
elif (mapping[my_choice] - computer_choice) % 3 == 1:
    print("It's a Win")
```
Because the game options form a cycle (Rock > Scissors > Paper > Rock), the mathematical relationship between the indices (0, 1, 2) can determine the outcome efficiently:

Tie: ```User == Computer```

Win: ```(User - Computer) % 3 == 1```

Loss: Any other result.

🚀 How to Run
Ensure you have Python installed.

Clone this repository or download the file.

Run the script in your terminal:
```
python rock_paper_scissors.py
  ```
🎮 Example Usage
  ```
Choose between Rock, Paper, Scissors or Type 0, 1, 2: Rock

You chose: Rock
    _______
---'   ____)
      (_____)
      (_____)
      (____)
---.__(___)

Your opponent chose: Scissors
    _______
---'   ____)____
          ______)
       __________)
      (____)
---.__(___)

It's a Win
  ```
