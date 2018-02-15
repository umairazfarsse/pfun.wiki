# Lab 05
Using functions properly
```
#Sample 1
#
#Run the file 
import time
 
seconds = 0

while True:
    
    print("Seconds:" + str(seconds))
    time.sleep(1)   # Delay for 1 second.
    seconds += 1    # Same as seconds = seconds + 1


#Lab Excercise 1:
#===============

#Change the code above such that it will display minutes as well.
#There are 60 seconds in a minute. If the number of seconds is
#greater than or equal to 60, the program should display the number of minutes in
#that many seconds.

#Lab Excercise 2:
#===============

#Change the code above such that it will display hours as well.
#There are 60 minutes in an hour. If the number of minutes is
#greater than or equal to 60, the program should display the number of hours in
#that many minutes.

#Set seconds = 59 to check your code.
    
#Lab Excercise 3:
#================
    
# Change the code above such that it will display different messages
# when you turn on your laptop.

# When you turn on your laptop, it will take 10 seconds to display the screen.
# After that 'Login Here' message will be displayed.
# You will be asked to enter UserID and Password.
# After entering UserID and Password ,'Setting up your profile' message will be displayed for 8 seconds. 
# Then 'Welcome' message will be displayed.

# Also display total time in seconds that your Windows took to start.
```

***
```
#Pakistan Time Zone Converter

'''
#Pakistan is 10 hours ahead of Washington, DC, USA
def time_in_USA(hh , mm , ss):

    hh = hh - 10 
    #Check for valid hour.
    if(hh is valid): 
        print("Washington, DC, USA Time : " + str(hh) + ' : ' + str(mm)+ ' : ' + str(ss))

#Pakistan is 30 minutes ahead of Kabul, Afghanistan
def time_in_Afghanistan():



#Pakistan is 6 hours off from Sydney, Australia
def time_in_Sydney():


'''    

#Run the code:

print('Time in Pakistan')

#Enter valid time:

hours   = int (input('Input hours : '))
minutes = int (input('Input minutes : '))
seconds = int (input('Input seconds : '))

print("Pakistan's Time : " + str(hours) + ' : ' + str(minutes)+ ' : ' + str(seconds))


#time_in_USA(hours ,minutes, seconds)

#Lab Exercise 1:
#==============
#Change the code above such that the program should check for valid hours ,minutes and seconds.
#Keep asking user until the user enters valid time.

#Valid value for hours are between 0 to 24.
#Valid value for minutes are between 0 to 60.
#Valid value for minutes are between 0 to 60.

#Lab Exercise 2:
#==============
#Implement the functions given above.
#Print the converted time in USA , Australia , Afghanistan

#Also write a function that prints time in Brazil
#Pakistan is 7 hours ahead of Brasilia - Federal District, Brazil
```

***

```
#Function
def convertCurrency( amount , country ):

    currency = 0
    print('Converted Currency')
    if country == 'USD':
        currency = 0 #calculate here
        
    # Convert the amount in pkr to usd.
    # 1 US Dollar  = 110.74 PKR
    # print the converted currency in words.
    # 5000 PKR = 45.15 USD  is 'Forty five dollars and 15 cents' in words


    
    #Euro and British pound conversion missing here.

choice = 'Yes'     #our choice is 'Yes' by default
while(choice == 'Yes' or choice == 'yes'):  #the user can enter these two ways

    pkrCurrency = float( input('Enter currency in Pakistani Rupee : '))

    print('In which currency you want to convert this amount? ')
    print("1.\tUS Dollar:")
    print("2.\tEuro:")
    print("3.\tBritish Pound:")
    
    choice = input('Your answer here : ')


    if choice == '1' or choice == 'US Dollar'  :
        choice = 'USD'
        convertCurrency( pkrCurrency , choice)
        
    print("Do you want to convert again?")
    choice = input("Ans:")  #The loop will end if the choice is not 'Yes'

#Exercise:
#========
    
# Complete the above code.
# You have to complete IF block to call the function convertCurrency() for other conversions
# as well.
# Code is also missing in convertCurrency() function for other conversions.Complete this.

```