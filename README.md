# question 1
#student_name, _count and myAge are valid variable names because they follow Python naming rules.
student_name = "Sarah"
_count = 10
myAge = 19

print(student_name)
print(_count)
print(myAge)

#question 2
age = 19
gpa = 3.5
name = "Sarah"
is_enrolled = True

print(age, type(age))
print(gpa, type(gpa))
print(name, type(name))
print(is_enrolled, type(is_enrolled))

# question 3
text = "Python Programming"

# Length
print(len(text))

# Uppercase and lowercase
print(text.upper())
print(text.lower())

# First and last characters
print(text[0])
print(text[-1])

# Slicing
print(text[0:6])

# Replace
print(text.replace("Programming", "Basics"))

# question 4
#num1 = input("Enter first number: ")
#num2 = input("Enter second number: ")

#print("Sum =", num1 + num2)
# The error occurred because the input() function returns values as strings, so we used int() to convert them into integers before performing addition.

num1 = input("Enter first number: ")
num2 = input("Enter second number: ")

# Convert strings into integers
num1 = int(num1)
num2 = int(num2)

# Calculate sum
print("Sum =", num1 + num2)

# question 5
print(int("25") + 5)
print(int(7.9))
print(float("3.5") * 2)
print(str(100) + "1")
print(bool(0))
print(bool("False"))

# These two expressions will give errors
# print(int("hello"))
# print(int("3.5"))

# question 6
from datetime import datetime

name = input("Enter your name: ")
birth_year = int(input("Enter your birth year: "))

current_year = datetime.now().year

age = current_year - birth_year

print("Hello", name, "you are", age, "years old.")

print("In 10 years, you will be", age + 10, "years old.")

# question 7
fruits = ["Apple", "Mango", "Banana", "Orange", "Grapes"]

print(fruits[0])
print(fruits[-1])

fruits[1] = "Pineapple"

print(fruits)

print(len(fruits))

# question 8
numbers = [40, 10, 30, 20]

numbers.append(50)
print(numbers)

numbers.insert(0, 5)
print(numbers)

numbers.remove(30)
print(numbers)

numbers.pop()
print(numbers)

numbers.sort()
print(numbers)

numbers.reverse()
print(numbers)

# question 9
student = {
    "name": "Sarah",
    "age": 19,
    "grade": "A"}

student["city"] = "Karachi"

print(student["name"])
print(student.get("name"))

student["age"] = 20

student.pop("grade")

print(student)

# question 10
name = input("Enter student name: ")
age = int(input("Enter student age: "))
subject1 = input("Enter first subject: ")
subject2 = input("Enter second subject: ")
subject3 = input("Enter third subject: ")

student = {
    "name": name,
    "age": age,
    "subjects": [subject1, subject2, subject3]
}

student["subjects"].append("Computer Science")

print("\nStudent Summary")
print("Name:", student["name"])
print("Age:", student["age"])
print("Subjects:", student["subjects"])

for key, value in student.items():
    print(key, ":", value)
