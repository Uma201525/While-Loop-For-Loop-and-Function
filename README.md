# Python Basics: While Loops, For Loops, and Functions

A beginner-friendly collection of Python mini-projects demonstrating **while loops with control statements**, **for loops**, and **functions**.

---

## Table of Contents

1. [Number Guessing Game (While Loop & Control Statements)](#1-number-guessing-game-while-loop--control-statements)
2. [Multiplication Table Generator (For Loop)](#2-multiplication-table-generator-for-loop)
3. [BMI Calculator (Functions)](#3-bmi-calculator-functions)
4. [How to Run](#how-to-run)

---

## 1. Number Guessing Game (While Loop & Control Statements)

This project demonstrates how to use `while` loops, `if/elif/else` conditionals, `try/except` error handling, and control statements (`break` and `continue`) to build an interactive guessing game.

### Step 1: Set Up the Game (Unlimited Attempts)
Generates a random secret number between 1 and 10 and loops until the user guesses correctly.

```python
import random

secret_number = random.randint(1, 10)
print("Welcome to the Number Guessing Game!")
print("I have chosen a number between 1 and 10. Can you guess it?")

while True:
    guess = int(input("Enter your guess (1-10): "))
    if guess < 1 or guess > 10:
        print("Please enter a valid number between 1 and 10 only!")
        continue
    if guess == secret_number:
        print(f"Congratulations! You guessed the correct number: {secret_number}")
        break
    else:
        print("Wrong guess! Try again.")

Sample Output:
        Welcome to the Number Guessing Game!
I have chosen a number between 1 and 10. Can you guess it?
Enter your guess (1-10): 4
Congratulations! You guessed the correct number: 4

Step 2: Prompt the User (Limited Attempts)
Limits the player to 3 attempts and displays the remaining tries after each incorrect guess.

import random

secret_number = random.randint(1, 10)
attempts = 3
print("Welcome to the Number Guessing Game!")
print("I have chosen a number between 1 and 10. Can you guess it?")

while attempts > 0:
    guess = int(input(f"Enter your guess (1-10) [{attempts} attempts left]: "))
    if guess < 1 or guess > 10:
        print("Please enter a valid number between 1 and 10 only!")
        continue
    if guess == secret_number:
        print(f"Congratulations! You guessed the correct number: {secret_number}")
        break
    else:
        attempts -= 1
        if attempts > 0:
            print(f"Wrong guess! Try again. Attempts left: {attempts}")
        else:
            print(f"Game over! You've used all attempts. The secret number was {secret_number}.")

            Welcome to the Number Guessing Game!
I have chosen a number between 1 and 10. Can you guess it?
Enter your guess (1-10) [3 attempts left]: 6
Wrong guess! Try again. Attempts left: 2
Enter your guess (1-10) [2 attempts left]: 7
Wrong guess! Try again. Attempts left: 1
Enter your guess (1-10) [1 attempts left]: 4
Game over! You've used all attempts. The secret number was 2.


Step 3: Implement the Guessing Logic (Hints & Input Validation)
Adds try/except ValueError validation for non-integer inputs, increases the limit to 5 attempts, and gives "Too high" / "Too low" hints.

import random

secret_number = random.randint(1, 10)
max_attempts = 5
attempts = 0

while attempts < max_attempts:
    try:
        guess = int(input("Guess a number between 1 and 10: "))
    except ValueError:
        print("Invalid input. Please enter a whole number.")
        continue

    if guess < 1 or guess > 10:
        print("Out of range! Please guess a number between 1 and 10.")
        continue

    attempts += 1

    if guess > secret_number:
        print("Too high! Your guess is greater than the secret number.")
    elif guess < secret_number:
        print("Too low! Your guess is lower than the secret number.")
    else:
        print(f"Congratulations! You guessed the secret number in {attempts} attempts.")
        break
else:
    print(f"Game over! You ran out of attempts. The secret number was {secret_number}.")


    Guess a number between 1 and 10: 5
Too low! Your guess is lower than the secret number.
Guess a number between 1 and 10: 8
Too low! Your guess is lower than the secret number.
Guess a number between 1 and 10: 10
Congratulations! You guessed the secret number in 3 attempts.

Step 4: Control Statements (Streamlined Version)

import random

secret_number = random.randint(1, 10)
max_attempts = 5
attempts = 0
print("Welcome to the Number Guessing Game!")

while attempts < max_attempts:
    try:
        guess = int(input("Guess the number (between 1 and 10): "))
    except ValueError:
        print("Invalid input. Please enter a number between 1 and 10.")
        continue

    if guess < 1 or guess > 10:
        print("Your guess is out of range. Please guess a number between 1 and 10.")
        continue

    attempts += 1

    if guess > secret_number:
        print("Too high. Try again.")
    elif guess < secret_number:
        print("Too low. Try again.")
    else:
        print("Congratulations! You guessed the correct number.")
        break
else:
    print("Better luck next time!")

    Welcome to the Number Guessing Game!
Guess the number (between 1 and 10): 5
Too high. Try again.
Guess the number (between 1 and 10): 7
Too high. Try again.
Guess the number (between 1 and 10): 10
Too high. Try again.
Guess the number (between 1 and 10): 9
Too high. Try again.
Guess the number (between 1 and 10): 8
Too high. Try again.
Better luck next time!


2. Multiplication Table Generator (For Loop)

number = int(input("Enter the number for which you want the multiplication table: "))

for i in range(1, 11):
    result = number * i
    print(f"{number} x {i} = {result}")

    Enter the number for which you want the multiplication table: 6
6 x 1 = 6
6 x 2 = 12
6 x 3 = 18
6 x 4 = 24
6 x 5 = 30
6 x 6 = 36
6 x 7 = 42
6 x 8 = 48
6 x 9 = 54
6 x 10 = 60

3. BMI Calculator (Functions)

def calculate_bmi(weight, height):
    return weight / (height ** 2)

weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))

bmi = calculate_bmi(weight, height)
print(f"Your BMI is: {bmi:.2f}")

Enter your weight in kg: 60
Enter your height in meters: 1.62
Your BMI is: 22.86
