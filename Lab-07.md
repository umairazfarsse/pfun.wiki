Recursion and For Loops
```
#This lab is about understanding loops and recursion. We will try to learn
#both concepts by looking at a few examples and then work with a few exercises.

#let us look at a simple for loop

for i in range(2):
    print(i)

#now compile this code

#We can see that the loop runs twice. In the beginning, the value of i is 0
#All for loops start that way by default
#The value then becomes 1 and finally since 2 will take it beyond the range
#the loop stops there
#We can safely say that 2 is the stopping condition for this loop

#With that stopping condition in mind, we look at recursion

#in recursion, the same function is called over and over again, till a stopping
#condition is met. Lets try to replicate what we did in the loop using recursion

'''
def Counter(i):
    if i == 2:      #this is the stopping condition
        return
    print(i)        #We are just printing the value of i
    Counter(i+1)    #Calling the same function again but this time adding 1 to i

Counter(0)
'''

#Now lets look at some other code to get our bearings
'''
name = "Clive Barker"
print(name)                 #printing the name
print(name[0])              #printing the first letter
print(len(name))            #printing the length of the name
print(name[len(name) - 1])  #printing the last letter
'''

'''
for i in range(5):
    print(name[i])          #Question 1: How to print the first name in one line? 5 min

for i in range(len(name)):  #prints the entire name with one letter in each line
    print(name[i])
'''

#We can see the the loop is starting from 0 and goes on to the stopping condition

#now we would like to replicate that using recursion

'''
def RecurCounter1(i):
    if i == len(name):
        return
    print(name[i])
    RecurCounter1(i+1)

RecurCounter1(0)             #Question 2: How to reverse print the name? 5 min
'''

'''
def RecurCounter2(i):
    if i < 0:
        return    
    RecurCounter2(i-1)
    print(name[i], end="")

RecurCounter2(len(name)-1)
print()
'''

#Another way of using for loop
'''
prefixes = 'JKLMNPRST'

suffix = 'ack'
for letter in prefixes:
    print(letter + suffix)
'''
#Finding a letter in string
#We now try to find a letter in a string and report its position


#letter = input("Enter a letter of your choice and press enter: ")

'''

position = ""

for i in range(len(name)):
    if name[i] == letter:
        position = position + str(i) +", "

if len(position) > 0:
    position = position[0: len(position)-2]
else:
    print("There is no letter '", letter,"' present")

print("The letter '", letter,"' is present at the following position/s: ",position, sep="")
'''

'''
position = ""

def RecurFinder(letter, position, name, i):
    if i == len(name):
        return position
    if name[i] == letter:
        position = position + str(i) + ", "
    return RecurFinder(letter, position, name, i+1)


position = RecurFinder(letter, position, name, 0)
position = position[0: len(position)-2]
print("The letter '", letter,"' is present at the following position/s: ",position, sep="")
'''
'''
import random

text = "This is some crazy text"

print(ord(' '))

for i in range(0,len(text)):
    if ord(text[i]) != 32:
        if ord(text[i]) > 96:
            if(random.randint(0,1) == 0):
                temp = ord(text[i])
                temp-=32
                print(chr(temp), end="")
            else:
                print(text[i], end="")
        else:
            print(text[i], end="")
    else:
        print(text[i], end="")
'''

#Exercise 1:

#consider the following string:

#numbers = "0213230319"

#the numbers in the string signify the english alphabets for example:
#02 represents the letter b
#13 represents the letter m

#write a code that prints these letters based on the given string

#Exercise 2:
#using the numbers string in the above exercise, write a code that
#prints all the english alphabets out but the alphabets in the
#numbers string must be capatalized

#Exercise 3:
#write a function that takes in your first name. It then removes every second
#letter from your name and stores them in a separate string.
#your shortened name is also stored in a separate string
#it then joins the two strings together

#Exercise 4:
#write another function that takes the resultant string in Exercise 3 and returns
#it to the actual name. This should work with any name. Come up with your solution
```
***
```
#Write a function that prints numbers from 0 to 9 by using loops
def CounterWithIteration(n):
    #Add code here

#Write a function that prints numbers from 0 to 9 by using Recursion
def CounterWithRecursion(n):
    #Add code here

#Write a function that prints numbers from 9 to 0 by using loops
def ReverseCounterWithRecursion(n):
    #Add code here

#Write a function that searches an alphabet in a string
def SearchingAnAlphabet(alphabetToSearch, theString):
    #Add code here

#Write a function that searches an alphabet in a string and tells about its location in string
def SearchingTheAlphabetLocation(alphabetToSearch, theString):
    #Add code here

#Draw a rectangle of defined length and width but empty from inside
def Rectangle(width, height):
    #Add code here

#You should call functions like this
CounterWithIteration(0)
CounterWithRecursion(0)
ReverseCounterWithRecursion(0)
SearchingAnAlphabet('g', 'This is an incredible game')
SearchingTheAlphabetLocation('g', 'This is an incredible game')
Rectangle(6, 8)

##Two frogs named 'FrogPrime' and 'Frogatron' are in a well of depth 1000 feet. They decide to race each other to the top to see who is the winner.
##
##Both frogs can jump 4 feet at a time but slide down 1 foot every time, thus making the total distance covered to be 3 feet.
##
##FrogPrime has a 2% chance to get an adrenaline rush and jump 5 feet.
##Frogatron has special claws that have a 2% chance to grab on to a wall, thus it does not slide down 1 foot if the claws connect
##
##The frogs will keep on jumping till one of them clears the well and is declared the winner.
## 
##Your program should simulate this behavior. It should find out the winner and report it. It should also report if there is a tie.
##
##It should also display the progress of the frogs at every 50th jump.
##
##It should also display the total number of jumps once the competition is over.
##
##The output should be similar to this:
##
##Distance covered by frogPrime= 3
##Distance covered by frogatron= 3
##Distance covered by frogPrime= 159
##Distance covered by frogatron= 155
##Distance covered by frogPrime= 314
##Distance covered by frogatron= 307
##Distance covered by frogPrime= 473
##Distance covered by frogatron= 464
##Distance covered by frogPrime= 631
##Distance covered by frogatron= 630
##Distance covered by frogPrime= 798
##Distance covered by frogatron= 800
##Distance covered by frogPrime= 977
##Distance covered by frogatron= 979
##frogatron is winner
##Total jumps= 307
```