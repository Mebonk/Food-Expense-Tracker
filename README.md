# Food-Expense-Tracker

## Overview

Food Expense Tracker is a simple Python project that allows users to record food purchases and their prices, then generate a receipt showing the total amount spent.

The project was created as a beginner Python exercise to practice working with user input, loops, lists, and SQLite databases.

## Features

* Add food items and their prices
* Quit the program by typing `q`
* Store food data in a SQLite database
* Display a receipt showing purchased foods and their prices
* Calculate the total expense

## Project Structure

```
food-expense-tracker/
│
├── tracker.py        # main program that handles input and database storage
├── shopping_cart.py  # list-based version used to practice cart logic
└── foods.db          # SQLite database storing food records
```

## Technologies Used

* Python 3
* SQLite (sqlite3 module)
* Visual Studio Code

## How to Run the Program

1. Clone the repository or download the files.
2. Open the folder in Visual Studio Code.
3. Run the program in the terminal:

```
python tracker.py
```

4. Enter food items and prices when prompted.
5. Type `q` to finish and view the receipt.

## Example

```
enter a food to buy (q to quit): pizza
enter the price of a pizza: $10
enter a food to buy (q to quit): ramen
enter the price of a ramen: $5
enter a food to buy (q to quit): q

----- YOUR CART -----
pizza - $10
ramen - $5

Total: $15
```

## Learning Goals

This project helped practice:

* Python loops and conditionals
* Lists and data storage
* Basic SQL commands
* Working with SQLite databases
* Writing simple command-line applications

## Acknowledgements

This project was developed as a learning exercise using online programming resources and AI-assisted explanations to better understand Python concepts.
