# PYTHON: Odd-or-even-number

num = int(input("Enter any number: "))
flag = num%2
if flag == 0:
    print(num, "is an even number")
elif flag == 1:
    print(num, "is an odd number")
else:
    print("Error, Invalid input")


Output:

Enter any number: 22
22 is an even number
