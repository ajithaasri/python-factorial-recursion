# python-factorial-recursion

# Python program to find the factorial of a number using recursion

def fact(n):
    if n == 0 or n == 1:  # Factorial of 0 and 1 is 1
        return 1
    else:
        return n * fact(n - 1)

# Input number
num = int(input("Enter an integer: "))

# Check for negative numbers
if num < 0:
    print("Factorial is not defined for negative numbers.")
else:
    result = fact(num)
    print("The factorial of", num, "is:", result)

OUTPUT:

Enter an integer: 5
The factorial of 5 is: 120
