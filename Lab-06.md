Functions, parameters and return statement
```
#A function is a collection of code that is reusable and can work on different values
#normally, the idea is that, you want to get something done. You know how it can be done
#but the results vary on the type of input

#suppose, you want to calculate the weight of oranges
#you use a weighing machine
#The weighing machine is a function, whatever number of oranges we give it, it will calculate the weight and then return you a certain value
#if you do not give it anything, it just returns the default value of zero

#Example

def Cube(number):
    ans = number**3
    return ans

ans = Cube(3)
#print(ans)



#Write a program to input radius of circle from user and
#find diameter, circumference and area of the given circle using the following function.

#getDiameter(radius)
#getCircumference(radius)
#getArea(radius) 

#All the above three functions uses one parameter i.e.
#radius of circle to calculate output. and return output


#[Define functions here]




print('Enter radius of circle: ')
radius = float(input())

dia = getDiameter(radius)   #Call getDiameter function
                            




print('Diameter of the circle :' , dia)



#Lab Exercise:
#============
# Define the following functions above:
#   getDiameter(radius)     
#   getCircumference(radius)
#   getArea(radius)


#Call these functions to calculate diameter, circumference and area of the given circle.
```

***

```
'''
To get started with PyCharm, let’s write a Python script.

Let’s start our project: if you’re on the Welcome screen, click Create New Project.
 If you’ve already got a project open, choose File | New Project.
Choose the project location.
Then click the Create button at the bottom of the New Project dialog.
Creating a Python file

Select the project root and click right mouse button
Choose the option Python file from the pop-up window, and then type the new file name 'Square'.

PyCharm creates a new Python file and opens it for editing.

Copy the content of this file in to Square.py and run it.


The temperature was reported as going down each day, so we want to know the first day that it went up.
The temperature and the weather condition for each day are what the program has to read and it has to report the
temperature and the weather condition for the day when the temperature dipped to a minimum before it went up.

'''
i = 1
print('Here are the first 5 powers of 2: ')
while (i < 5):

    print(i*i)
    i = i + 1

#Exercise 1:
#===========
#Change the code above such that it will print the square of first 7 numbers.
#Change the code above such that it will print the sum of squares of first 7 numbers.

#Exercise 2:
#===========
#Change the code above such that it will read temperature (in Fahrenheit) of 7 days
#and compute the average temperature of the week.


#Exercise 3:
#===========
#Change the code above such that it will convert the temperature of each day from Fahrenheit
#to celcius.

#Using return statement:
#=======================
#Exercise 4:
#===========
#Write a function 'fahrenheit_to_celcuis(temp)' that will take 'temp' parameter(temp -> temperature in Fahrenheit)
#and convert it in to celcius.
# [Important : define the function at the top of this file]
#Change the code above such that while loop block should call this function for the temperature conversion of each day
#and compute the average temperature of the week in celcius.

```
***
```
#Exercise 1:
#==========
#Write a function that confirms side1, side2, and side3 of a triangle are positive and non-zero.



#Exercise 2:
#==========
#A triangle is valid if sum of its two sides is greater than the third side.
#The triangle is valid , if all three conditions are satisfied.
# side1 + side2 > side3
# side1 + side3 > side2 and
# side2 + side3 > side1

#Write a function that checks to see if side1, side2, and side3 corresponds to a correctlyformed triangle.
#[Precondition : sides of triangle are positive and non-zero]


#Perimeter of an triangle.
#=========================
#The perimeter is the total distance around the outside, which can be found by adding together
#the length of each side.
def perimeter(side1 , side2 , side3):

    return (side1 + side2 + side3)



#Exercise 3:
#==========
#The area of an arbitrary triangle can be computed using the formula
#area = √(s(s - side1)(s - side2)(s - side3))
#where side1, side2, and side3 are the lengths of the sides, and s is the semiperimeter.
#s = (side1 + side2 + side3)/2


#Write a function to calculate the semiperimeter of a triangle.
#The semiperimeter of a triangle is half its perimeter.

# [Precondition : sides of triangle can correctly form a triangle]


#Exercise 4:
#==========
#Write a function to calculate the area of a triangle.




side1 = int(input('Enter side 1: '))
side2 = int(input('Enter side 2: '))
side3 = int(input('Enter side 3: '))
```