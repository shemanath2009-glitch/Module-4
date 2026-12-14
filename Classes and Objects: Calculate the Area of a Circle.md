# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

import math

class cse:
    def mech(self, r):
        return math.pi * r ** 2

r = float(input("Enter the radius of the circle: "))

obj = cse()
area = obj.mech(r)

print("The area of the circle is:", area)

## Output

<img width="1866" height="92" alt="image" src="https://github.com/user-attachments/assets/ccb5cbd8-b160-44a2-99d7-268a35cdeef5" />


## Result

"The Python program using a class named cse and a method named mech to calculate the area of a circle was executed successfully. For a radius of 4, the output was 78.53981633974483, which matches π × 5²."
