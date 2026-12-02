1\.**sila wants to know how the Arithmetic operators are performing in programming.could you please help her to learn the Arithmetic calculation.**



**Input Format**



**First input consist of integer**

**second input consist of integer**

**Constraints**



**No Constraints**



**Output Format**



**execute the Arithmetic calculation values.**

**Sample Input 0**



**45**

**7**

**Sample Output 0**



**Addition=52**

**Subtraction=38**

**Multiplication=315**

**Division=6**

**Modulo=3**


PROGRAM:

x=int(input())

y=int(input())

print("Addition="+str(x+y))

print("Subtraction="+str(x-y))

print("Multiplication="+str(x\*y))

print("Division="+str(x//y))

print("Modulo="+str(x%y))



**2.John wants to know how to calculate the subject marks.could you please help him to learn marks calculation in programming.**



**Input Format**



**First input consists of String**

**Second input consists of integer**

**Third input consists of integer**

**Fourth input consists of integer**

**Fifth input consists of integer**

**Sixth input consists of integer**

**Constraints**



**No Constraints**



**Output Format**



**Execute the total and Average Marks.**

**Sample Input 0**



**John**

**100**

**99**

**100**

**100**

**99**

**Sample Output 0**



**Name of the Student:John**

**Total marks:498**

**Average marks:99.6**



PROGRAM:

a=input()

b=int(input())

c=int(input())

d=int(input())

e=int(input())

f=int(input())

print("Name of the Student:"+str(a))

print("Total marks:"+str(b+c+d+e+f))

print("Average marks:"+str((b+c+d+e+f)/5))



3\.**Veena wants to learn shape calculation for Square,Rectangle,Circle,Triangle to implements in programming.Could you please help her to how to write the program. Notes: - Square formula:4a - Rectangle formula:2(l+w) - Circle formula:2πr - Triangle formula:side+base+side**



**Input Format**



**First input consist of integer for side.**

**Second and third input consists of integer for Length and Width.**

**forth input consist of radius.**

**Fifth,Sixth and Seventh input consist of Base1,side and Base2 .**

**Constraints**



**No Constraints**



**Output Format**



**Execute the area of shape calculation values.**

**Sample Input 0**



**9**

**8**

**7**

**6**

**5**

**4**

**3**

**Sample Output 0**



**Perimeter of Square:36**

**Perimeter of Rectangle:30**

**Perimeter of Circle:37.69**

**Perimeter of Triangle:12**



PROGRAM:

side=int(input())

length=int(input())

width=int(input())

radius=int(input())

base1,side1,base2=int(input()),int(input()),int(input())

print("Perimeter of Square:"+str(4\*side))

print("Perimeter of Rectangle:"+str(2\*(length+width)))

print("Perimeter of Circle:{:.2f}".format(2 \* 3.141 \* radius))

print("Perimeter of Triangle:"+str(base1+side1+base2))



4\.**Veena wants to learn shape calculation for Square,Rectangle,Circle,Triangle to implements in programming.Could you please help her to how to write the program. - Square formula:a\*a - Rectangle formula:l\*b - Circle formula:πr^2 - Triangle formula:1/2\*(b\*h)**



**Input Format**



**First input consist of integer for side.**

**Second and third input consists of integer for Length and breadth.**

**forth input consist of radius.**

**Fifth and Sixth input consist of Base and height.**

**Constraints**



**No Constraints**



**Output Format**



**Execute the area of shape calculation values.**

**Sample Input 0**



**2**

**3**

**2**

**3**

**6**

**5**

**Sample Output 0**



**Area of Square=4**

**Area of Rectangle=6**

**Area of Circle=28.27**

**Area of Triangle=15**

**Sample Input 1**



**2**

**3**

**4**

**5**

**6**

**7**

**Sample Output 1**



**Area of Square=4**

**Area of Rectangle=12**

**Area of Circle=78.53**

**Area of Triangle=21**



PROGRAM:

import math

side=int(input())

length=int(input())

breath=int(input())

radius=int(input())

base,height=int(input()),int(input())

print("Area of Square="+str(side\*side))

print("Area of Rectangle="+str(length\*breath))

print("Area of Circle={0}".format(((int(math.pi\*radius\*radius\*100))/100)))

print("Area of Triangle="+str(int(0.5\*base\*height)))



5\.**ohra went to a movie with his friends in a Wave theatre and during break time he bought pizzas, puffs and cool drinks. Consider the following prices :**



**Rs.100/pizza Rs.20/puffs Rs.10/cooldrink Generate a bill for What Vohra has bought.**



**Input Format**



**Sample Input 1:**



**Enter the no of pizzas bought:10**



**Enter the no of puffs bought:12**



**Enter the no of cool drinks bought:5**



**Constraints**



**Constraints: No Constraints**



**Output Format**



**Sample Output 1:**



**Bill Details**



**No of pizzas:10**



**No of puffs:12**



**No of cooldrinks:5**



**Total price=1290**



**Sample Input 0**



**12**

**7**

**3**

**Sample Output 0**



**Bill Details**

**No of pizzas:12**

**No of puffs:7**

**No of cooldrinks:3**

**Total price=1370**

**ENJOY THE SHOW!!!**

**Sample Input 1**



**11**

**12**

**19**

**Sample Output 1**



**Bill Details**

**No of pizzas:11**

**No of puffs:12**

**No of cooldrinks:19**

**Total price=1530**

**ENJOY THE SHOW!!!**



PROGRAM:

pizza = int(input())

puffs = int(input())

cooldrink = int(input())

total = pizza \* 100 + puffs \* 20 + cooldrink \* 10

print("Bill Details")

print("No of pizzas:" + str(pizza))

print("No of puffs:" + str(puffs))

print("No of cooldrinks:" + str(cooldrink))

print("Total price=" + str(total))

print("ENJOY THE SHOW!!!")



6\.**Alice wanted to start a business and she was looking for a venture capitalist. Through her friend Bob, she met the owner of a construction company who is interested to invest in an emerging business. Looking at the business proposal, the owner was very much impressed with Alice's work. So he decided to invest in Alice's business and hence gave a green signal to go ahead with the project.**



**Alice bought Rs.X for a period of Y years from the owner at R% interest per annum. Find the rate of interest and the total amount to be given by Alice to the owner. The owner impressed by proper repayment of the financed amount decides to give a special offer of 2% discount on the total interest at the end of the settlement. Find the amount given back by Alice and also find the total amount. (Note: All rupee values should be in two decimal points).**



**Input Format**



**Input consists of 3 integers. - The first integer corresponds to the principal amount borrowed by Alice. - The second integer corresponds to the rate of interest - The third integer corresponds to the number of years.**



**Constraints**



**No Constraints**



**Output Format**



**The output consists of 4 floating point values. - The first value corresponds to the interest. - The second corresponds to the amount. - The third value corresponds to the discount. - The last value corresponds to the final settlement. - All floating point values are to be rounded off to two decimal places**



**Sample Input 0**



**100**

**1**

**10**

**Sample Output 0**



**10.00**

**110.00**

**0.20**

**109.80**

**Sample Input 1**



**7000**

**3**

**5**

**Sample Output 1**



**1050.00**

**8050.00**

**21.00**

**8029.00**



PROGRAM:

x = int(input())

r = int(input())

y = int(input())

interest = (x \* r \* y) / 100

amount = x + interest

discount = interest \* 2 / 100

final\_amount = amount - discount

print(f"{interest:.2f}")

print(f"{amount:.2f}")

print(f"{discount:.2f}")

print(f"{final\_amount:.2f}")



7\.**Each Sunday, a newspaper agency sells w copies of a special edition newspaper for Rs.x per copy. The cost to the agency of each newspaper is Rs.y. The agency pays a fixed cost for storage, delivery and so on of Rs.100 per Sunday. The newspaper agency wants to calculate the profit which it obtains only on Sundays. Can you please help them out by writing a program to compute the profit if w, x, and y are given.**



**Input Format**



**Input consists of 3 integers: w, x, and y.**

**w is the number of copies sold, x is the cost per copy and y is the cost the agency spends per copy.**

**Constraints**



**No Constraints**



**Output Format**



**The output consists of a single integer which corresponds to the profit obtained by the newspaper agency.**



**Sample Input 0**



**1000**

**2**

**1**

**Sample Output 0**



**900**

**Sample Input 1**



**200**

**4**

**2**

**Sample Output 1**



**300**



PROGRAM:

\# Enter your code here. Read input from STDIN. Print output to STDOUT

w = int(input())

x = int(input())

y = int(input())

profit= (w\*x)-(w\*y)-100

print(profit)



8\.**Having crossed the three-headed dog, Harry, Ron, and Hermoine went through a secret trap door in search of Sorcerer's stone. On the way, they passed through a room and found that the room has only one door opposite to them and the door through which they entered has shut once they entered the room. The door was very large with a four digit number imprinted on it. When Harry and Ron tried to open it by casting out spells, it didn't open. Having tried various spells both of them got fed up and they left the task to Hermoine. Hermoine on curiously observing the room found that a statement was written on the top of the room. It was written as follows "I will be always four" “I can only be opened when you add my first and last and enter it” “If you find a sign, you should not consider it” Help Hermoine break the code and open the door so that they can save the sorcerer's stone.**



**Input Format**



**Input consists of a single integer which is present on the door.**



**Constraints**



**No Constraints**



**Output Format**



**The output is a single integer.**



**Sample Input 0**



**1001**

**Sample Output 0**



**2**

**Sample Input 1**



**1543**

**Sample Output 1**



**4**



PROGRAM:

a=input()

b=int(a\[0])+int(a\[3])

print(b)



9\.**Imagine you are creating a program for a bookshop. Each book costs $10. You need to calculate the total cost for a customer based on the number of books they want to purchase. Write a C program to calculate the total bill.**



**Input Format**



**One integer input**



**Constraints**



**NO CONSTRAINTS**



**Output Format**



**Execute the final cost of the book**



**Sample Input 0**



**25**

**Sample Output 0**



**The total cost is: $250**

**Sample Input 1**



**100**

**Sample Output 1**



**The total cost is: $1000**



PROGRAM:

b=a\*10

print("The total cost is: $",b,sep="")



10\.**During Eid, a family is preparing gift boxes for their relatives. In addition to the planned gifts, they also decide to prepare a few extra gift boxes. Determine the total number of gifts prepared and the overall cost based on the price of each gift.**



**Input Format**



**First input for num of relatives**

**second input for extra gifts**

**third input for price of each gift**

**Constraints**



**No constraints**



**Output Format**



**Execute the total gifts and total cost of the gifts**



**Sample Input 0**



**8 4 12**

**Sample Output 0**



**Total gifts: 12**

**Total cost: $144**

**Sample Input 1**



**1 1 100**

**Sample Output 1**



**Total gifts: 2**

**Total cost: $200**



PROGRAM:

relatives,gifts,price=map(int,input().split())

a=relatives+gifts

b=a\*price

print("Total gifts:",a)

print("Total cost: $",b,sep="")



11\.**You are part of a school management team organizing a large educational trip. Hundreds of students are going, and your job is to arrange transport efficiently so that no student is left behind and resources are used wisely. Each school bus has a fixed seating capacity, and you must decide: How many buses are required to accommodate all students How many seats will remain empty in the last bus, since it may not be completely full Instead of manually counting or guessing, you need to build a program that takes the total number of students and bus capacity as input and uses mathematical operators to handle this calculation accurately.**



**Input Format**



**First input is for total no of students**

**Second input is for bus capacity**

**Constraints**



**No constraints**



**Output Format**



**Execute the total number of buses needed and seats left in last bus**



**Sample Input 0**



**120 50**

**Sample Output 0**



**Total buses needed: 3**

**Seats left in last bus: 30**

**Sample Input 1**



**200 60**

**Sample Output 1**



**Total buses needed: 4**

**Seats left in last bus: 40**



PROGRAM:

students, capacity = map(int, input().split())

buses = (students + capacity - 1) // capacity

seats\_left = (buses \* capacity) - students

print("Total buses needed:", buses) 

print("Seats left in last bus:", seats\_left)



12\.**You’re planning a road trip and want to calculate how far you’ll travel. You also have to consider the time spent on breaks. The car travels at a constant speed of 60 kilometers per hour. Write a program to calculate the total distance traveled after subtracting the time spent on stops.**



**Input Format**



**First input for the total time in hours**

**second input for total stop time in hours**

**Constraints**



**No constraints**



**Output Format**



**Execute the total distance travelled**



**Sample Input 0**



**3 0.5**

**Sample Output 0**



**The total distance traveled is: 150.00 km**

**Sample Input 1**



**7.5 2.5**

**Sample Output 1**



**The total distance traveled is: 300.00 km**


PROGRAM:

totaltime, stoptime = map(float, input().split())

traveltime = totaltime - stoptime

distance = traveltime \* 60

print("The total distance traveled is: {:.2f} km".format(distance))



13\.**Imagine that you are managing a simple bank account, and you need to calculate the balance after a deposit and a withdrawal. Write a program in C language that takes the initial balance, the amount to deposit, and the amount to withdraw as inputs from the user, and then calculates and displays the final balance.**



**Input Format**



**First input is an intial balance**

**Second inpiut is the deposit amount**

**third input is the withdrwal amount**

**Constraints**



**No constraints**



**Output Format**



**Execute the final bank balance.**

**Sample Input 0**



**750 0 250**

**Sample Output 0**



**Your final balance is: $500**

**Sample Input 1**



**0 500 200**

**Sample Output 1**



**Your final balance is: $300**



PROGRAM:

balance, deposit, withdraw = map(int, input().split())

final\_balance = balance + deposit - withdraw

print("Your final balance is: $", final\_balance, sep="")



14\.**A software application calculates a person's age in different time units. The application receives the person's current age in years. Write a program to convert the given age into months, weeks, and days. Assume that one year contains 12 months, 52 weeks, and 365 days. Display all three calculated values.**



**Input Format**



**A single integer representing the person's age in years.**



**Constraints**



**#include <cstdio>**

**#include <cstdlib>**

**#include <cstring>**

**#include <algorithm>**

**#include <iostream>**



**int p;**

**int main() {**

&#x20;   **ge();**

&#x20;   **vector<int> v;**

&#x20;   **return 0;**

**}**

**Output Format**



**Display the age in months.**

**Display the age in weeks.**

**Display the age in days.**

**Sample Input 0**



**25**

**Sample Output 0**



**Age in Months: 300**

**Age in Weeks: 1300**

**Age in Days: 9125**

**Sample Input 1**



**18**

**Sample Output 1**



**Age in Months: 216**

**Age in Weeks: 936**

**Age in Days: 6570**



PROGRAM:

age=int(input())

m=age\*12

w=age\*52

d=age\*365

print("Age in Months:",m)

print("Age in Weeks:",w)

print("Age in Days:",d)



15\.**An employee wants to calculate their monthly and annual savings based on their income and monthly expenses. The employee receives a fixed monthly salary and spends money on rent, food, and transportation. Write a program to calculate the total monthly expenses by adding all three expenses. Subtract the total expenses from the monthly salary to find the monthly savings. Finally, calculate the annual savings assuming the monthly savings remain constant throughout the year.**



**Input Format**



**First line contains the monthly salary.**

**Second line contains the monthly rent.**

**Third line contains the food expense.**

**Fourth line contains the transportation expense.**

**Constraints**



**No**



**Output Format**



**Display the total monthly expenses.**

**Display the monthly savings.**

**Display the annual savings.**

**Sample Input 0**



**35000 12500 6500 4000**

**Sample Output 0**



**Total Expenses: 23000**

**Monthly Savings: 12000**

**Annual Savings: 144000**



PROGRAM:

s,r,f,t=map(int,input().split())

t=(r+f+t)

m=s-t

a=m\*12

print("Total Expenses:",t)

print("Monthly Savings:",m)

print("Annual Savings:",a)



16\.**A digital wallet application allows customers to maintain their available balance after performing multiple transactions. Initially, the customer has a certain amount in their wallet. The customer performs three separate transactions. Write a program to calculate the total transaction amount by adding all three transactions. Subtract the total transaction amount from the initial wallet balance and display the remaining balance.**



**Input Format**



**First line contains the initial wallet balance.**

**Second line contains the first transaction amount.**

**Third line contains the second transaction amount.**

**Fourth line contains the third transaction amount.**

**Constraints**



**No**



**Output Format**



**Display the total transaction amount. Display the remaining wallet balance.**



**Sample Input 0**



**10000 1250 2300 750**

**Sample Output 0**



**Total Transactions: 4300**

**Remaining Balance: 5700**

**Sample Input 1**



**20000 4500 2500 1500**

**Sample Output 1**



**Total Transactions: 8500**

**Remaining Balance: 11500**



PROGRAM:

w,f,s,t=map(int,input().split())

tt=f+s+t

rs=w-tt

print("Total Transactions:",tt)

print("Remaining Balance:",rs)

17\.**An ATM needs to distribute cash to a customer using ₹500, ₹200, and ₹50 currency notes. The customer enters the withdrawal amount. Write a program to calculate the number of notes required for each denomination. Always use the largest available denomination first to minimize the number of notes. Display the number of ₹500 notes, ₹200 notes, and ₹50 notes required to complete the withdrawal.**



**Input Format**



**A single integer representing the withdrawal amount.**

**The withdrawal amount will be a multiple of ₹50.**

**Constraints**



**No**



**Output Format**



**Display the number of ₹500 notes.**

**Display the number of ₹200 notes.**

**Display the number of ₹50 notes.**

**Sample Input 0**



**18750**

**Sample Output 0**



**500 Notes: 37**

**200 Notes: 1**

**50 Notes: 1**

**Sample Input 1**



**2500**

**Sample Output 1**



**500 Notes: 5**

**200 Notes: 0**

**50 Notes: 0**


PROGRAM:

w=int(input())

a=w//500

w %= 500

b=w//200

w %= 200

c = w//50

print("500 Notes:",a)

print("200 Notes:",b)

print("50 Notes:",c)



18\.**A manufacturing company produces a specific quantity of products every day. Each product requires raw materials, labour, and packaging. The company wants to calculate the total manufacturing cost for the entire production batch. Write a program to calculate the individual cost per product by adding raw material cost, labour cost, and packaging cost. Multiply the individual cost by the total quantity produced to calculate the overall manufacturing cost.**



**Input Format**



**First line contains the total number of products manufactured.**

**Second line contains the raw material cost per product.**

**Third line contains the labour cost per product.**

**Fourth line contains the packaging cost per product.**

**Constraints**



**No**



**Output Format**



**Display the total cost per product.**

**Display the total manufacturing cost.**

**Sample Input 0**



**1250 85 35 15**

**Sample Output 0**



**Cost Per Product: 135**

**Total Manufacturing Cost: 168750**



PROGRAM:

tc,mc,lc,pc=map(int,input().split())

a=mc+lc+pc

b=tc\*a

print("Cost Per Product:",a)

print("Total Manufacturing Cost:",b)



19\.**A bank needs to distribute a specific amount of money to a customer using available currency denominations of ₹2,000, ₹500, ₹200, ₹100, ₹50, and ₹10. The bank wants to use the minimum possible number of notes. Write a program to calculate the number of notes required for each denomination. Always distribute the largest denomination first and use the remaining amount to calculate the next denomination.**



**Input Format**



**A single integer representing the total amount to be distributed.**

**The amount will be a multiple of ₹10.**

**Constraints**



**No**



**Output Format**



**Display the number of ₹2,000 notes. Display the number of ₹500 notes. Display the number of ₹200 notes. Display the number of ₹100 notes. Display the number of ₹50 notes. Display the number of ₹10 notes.**



**Sample Input 0**



**187650**

**Sample Output 0**



**2000 Notes: 93**

**500 Notes: 1**

**200 Notes: 0**

**100 Notes: 1**

**50 Notes: 1**

**10 Notes: 0**

**Sample Input 1**



**12360**

**Sample Output 1**



**2000 Notes: 6**

**500 Notes: 0**

**200 Notes: 1**

**100 Notes: 1**

**50 Notes: 1**

**10 Notes: 1**



PROGRAM:

t = int(input())

a = t // 2000

t = t % 2000

b = t // 500

t = t % 500

c = t // 200

t = t % 200

d = t // 100

t = t % 100

e = t // 50

t = t % 50

f = t // 10

print("2000 Notes:", a)

print("500 Notes:", b)

print("200 Notes:", c)

print("100 Notes:", d)

print("50 Notes:", e)

print("10 Notes:", f)







