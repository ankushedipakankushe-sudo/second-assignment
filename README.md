# second-assignment
# even or odd #
number = int(input("Enter a number: "))
if number % 2 == 0:
    print("The number is Even")
else:
    print("The number is Odd")

# Use for loop to iterate from 1 to 50
total = 0
for i in range(1, 51):
    total += i

print("The sum of integers from 1 to 50 is:", total)
