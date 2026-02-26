# Shopping Cart Program (C)

A simple terminal-based shopping cart program written in C.

This program allows the user to input an item name, its price, and the desired quantity. It then calculates and displays the total cost of the purchase.

## How It Works

The program prompts the user to enter:

* The name of the item they want to buy
* The price per item
* The quantity of items

The item name is collected using `fgets()` to allow for spaces in the input. The newline character (`\n`) is then removed using `strcspn()` to ensure the output is properly formatted.

The price and quantity are collected using `scanf()`. The total cost is calculated by multiplying the price by the quantity.

Finally, the program displays a purchase summary along with the total amount.

## Example Output

```
What item would you like to buy?: Apple
What is the price for each?: 2.50
How many would you like?: 4

You bought 4 Apple(s)
Total: $10.00
```

## Concepts Used

* Character arrays (strings)
* User input with `fgets()` and `scanf()`
* Removing newline characters from input
* Basic string handling with `<string.h>`
* Arithmetic operations
* Formatted output using `printf()`

## How to Compile and Run

Compile using GCC:

```
gcc main.c -o shoppingcart
```

Run on Linux / macOS:

```
./shoppingcart
```

Run on Windows (PowerShell):

```
.\shoppingcart
```

## Purpose

This project was created to practice basic C programming concepts such as user input, string handling, and simple calculations in a practical scenario.
