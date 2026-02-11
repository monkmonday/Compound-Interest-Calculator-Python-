📈 Compound Interest Calculator (Python)

This Python program calculates the compound interest earned on an investment over time.

It ensures that all inputs (principal, interest rate, and time) are valid by using input validation loops.

📄 File Structure
main.py
README.md

🚀 What This Program Does

Prompts the user for:

Principal amount

Annual interest rate (percentage)

Time in years

Prevents negative inputs

Calculates compound interest using the formula:

𝐴
=
𝑃
(
1
+
𝑟
100
)
𝑡
A=P(1+
100
r
	​

)
t

Where:

P = Principal

r = Interest rate

t = Time (years)

A = Final amount

Displays the final balance rounded to 2 decimal places

🛠️ How It Works

Uses while True loops to repeatedly ask for valid input

Ensures no negative values are accepted

Uses Python’s pow() function to calculate exponentiation

Formats output using f-strings

📄 Code Example
principle = 0
rate = 0
time = 0

while True:
    principle = float(input("Enter the principle amount : "))
    if principle < 0:
        print("Principle can't be less than zero")
    else:
        break

while True:
    rate = float(input("Enter the Intrest Rate : "))
    if rate < 0:
        print("Rate can't be less than zero")
    else:
        break

while True:
    time = float(input("Enter the time in year/s : "))
    if time < 0:
        print("Time can't be less than zero")
    else:
        break

total  = principle * pow((1+rate/100),time)
print(f"Balance after {time} years/s : ${total:.2f}")

▶️ How to Run

Make sure Python is installed

Open terminal in the project folder

Run:

python main.py

📌 Example Output
Enter the principle amount : 1000
Enter the Intrest Rate : 5
Enter the time in year/s : 3
Balance after 3.0 years/s : $1157.63

🎯 Learning Objectives

This project helps practice:

Input validation with while loops

Mathematical calculations in Python

Exponential growth formulas

Output formatting

Financial logic implementation
