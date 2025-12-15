Arbitrary Precision Calculator (C)
📌 Overview

The Arbitrary Precision Calculator (APC) is a C-based application that performs arithmetic operations on integers of unlimited length, overcoming the size limitations of built-in C data types such as int and long long.

The project is implemented using dynamic data structures and manual arithmetic logic, making it suitable for systems programming and embedded engineering practice.

🎯 Objectives

Perform arithmetic on very large integers

Avoid using any built-in big integer libraries

Implement accurate arithmetic using data structures

Strengthen understanding of low-level number manipulation

🧠 Technical Concepts Used

Doubly Linked Lists

Dynamic Memory Allocation

Bit-level and digit-level processing

Manual carry and borrow handling

Modular C programming

Command-line argument parsing

✨ Features

Supports integers of arbitrary length

Performs:

Addition

Subtraction

Multiplication

Division

Correct handling of positive and negative numbers

Accurate carry and borrow propagation

Modular and readable code structure

Command-line based execution

➕➖ Sign Handling in Output

The calculator correctly supports positive and negative results for all operations.

The sign (+ or -) is handled separately from digit storage

Digits are stored as absolute values in a linked list

The final result sign is determined using operand signs and magnitude comparison

Example
Input : 1000 - 2000
Output: -1000

🗂️ Project Structure
Arbitrary-Precision-Calculator/
├── main.c
├── add.c
├── sub.c
├── mul.c
├── div.c
├── list.c
├── list.h
├── calculator.h
└── README.md

⚙️ How It Works

Each digit of a number is stored in a node of a doubly linked list

Arithmetic operations are performed digit by digit

Carry and borrow are handled manually

The approach mimics manual mathematical calculation

No built-in large number libraries are used

▶️ How to Compile
gcc *.c -o apc

▶️ How to Run
./apc 123456789123456789 + 987654321987654321

🧪 Sample Outputs
Addition
Input : 999999999999 + 1
Output: 1000000000000

Subtraction
Input : 1000 - 2000
Output: -1000

Multiplication
Input : -12345 * 10
Output: -123450

Division
Input : -100 / 4
Output: -25

📌 Applications

Cryptography

Scientific computing

Financial calculations

Compiler and interpreter design

Systems and embedded programming practice

⚠️ Limitations

Supports integer arithmetic only

No floating-point operations

Division assumes valid, non-zero divisor

🔮 Future Enhancements

Floating-point arithmetic support

Power and modulo operations

Expression parsing (e.g., (a+b)*c)

Performance optimization

Unit testing framework

👨‍💻 Author

vaibhav chavan
Electronics & Telecommunication Engineering.
Embedded system Engineer.
C Programming | Data Structures | Embedded Systems.
