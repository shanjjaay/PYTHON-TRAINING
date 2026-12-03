1.Guna wants to know how to find whether the given values is positive or Negative.could you please help him to find the num type implements in programming



Input Format



one integer

Constraints



No Constraints



Output Format



if the given num is 5,execute the statement is Positive

if the given num is -5,execute the statement is Negative

if the given num is 0,execute the statement is Zero.

Sample Input 0



7

Sample Output 0



The Given Number 7 is Positive.

Sample Input 1



\-7

Sample Output 1



The Given Number -7 is Negative.

Sample Input 2



0

Sample Output 2



The Given Number 0 is Zero.



PROGRAM:

a=int(input())

if(a>0):

&#x20;   print(f"The Given Number {a} is Positive.")

elif(a<0):

&#x20;   print(f"The Given Number {a} is Negative.")

else:

&#x20;   print(f"The Given Number {a} is Zero.")



2.Dheena wants to know how the grading marks will works in education.could you please help him to learn the grading System. Note:-



100=Grade is S

90-99=Grade is A

80-89=Grade is B

70-79=Grade is C

60-69=Grade is D

50-59=Grade is E

<50=Fail

Get the subject marks from the user,then Find the average marks.Based on the average marks generate the Students grade marks.



Input Format



First input consists of String

Second input consists of integer

Third input consists of integer

Fourth input consists of integer

Fifth input consists of integer

Sixth input consists of integer

Constraints



No Constraints



Output Format



execute the total Marks,average marks and Grade Mark

Sample Input 0



John

100

99

100

100

99

Sample Output 0



Name of the Student:John

Total Mark:498

Average Mark:99.6

Grade Mark:A

Sample Input 1



Nivi

30

30

30

30

30

Sample Output 1



Name of the Student:Nivi

Total Mark:150

Average Mark:30.0

Grade Mark:Fail



PROGRAM:

a=input()

b=int(input())

c=int(input())

d=int(input())

e=int(input())

f=int(input())

g=(b+c+d+e+f)

h=g/5

print(f"Name of the Student:{a}")

print(f"Total Mark:{g}")

print(f"Average Mark:{h}")

if(h==100):

&#x20;   print("Grade Mark:S")

elif(h>=90 and h<100):

&#x20;   print("Grade Mark:A")

elif(h>=80 and h<90):

&#x20;   print("Grade Mark:B")

elif(h>=70 and h<80):

&#x20;   print("Grade Mark:C")

elif(h>=60 and h<70):

&#x20;   print("Grade Mark:D")

elif(h>=50 and h<60):

&#x20;   print("Grade Mark:E")

else:

&#x20;   print("Grade Mark:Fail")



3.Sanjay wants to learn the calculation of integer digits.could you please help him to implements the sum of digits in programming. Notes:- - If the integer is 45,separate the each digits (4+5) the output is 9.



Input Format



input consists of one integer.

Constraints



Given N is greater than 9 and lesser than 99

Output Format



execute the sum of digits values. Notes:-

If the input is above 100, execute the statements is "Invalid Input".

Sample Input 0



23

Sample Output 0



Sum of Digit 23 is 005

Sample Input 1



56

Sample Output 1



Sum of Digit 56 is 011

Sample Input 2



100

Sample Output 2



Invalid Input



PROGRAM:

a=int(input())

if(a<=9 or a>=99):

&#x20;   print("Invalid Input")

else:

&#x20;   b=(a%10)+((a//10)%10)

&#x20;   print(f"Sum of Digit {a} is {b:03d}")



4.Sela wants to learn the alphabets type to implements in the program.could you please her to implements the program.



Input Format



input consists of Character

Constraints



No Constraints



Output Format



if the Given input is A,print the statement is "Upper Case".

if the Given input is a,print the statement is "Lower Case".

if the Given input is 2,print the statement is "Number".

if the Given input is \&,print the statement is "Symbol".

Sample Input 0



A

Sample Output 0



The Given Character A is Upper Case...

Sample Input 1



a

Sample Output 1



The Given Character a is Lower Case...

Sample Input 2



4

Sample Output 2



The Given Character 4 is Number...

Sample Input 3



\#

Sample Output 3



The Given Character # is Symbol...



PROGRAM:

a=input()

if(a>="A" and a<="Z"):

&#x20;   print(f"The Given Character {a} is Upper Case...")

elif(a>="a" and a<="z"):

&#x20;   print(f"The Given Character {a} is Lower Case...")

elif(a>="0" and a<="9"):

&#x20;   print(f"The Given Character {a} is Number...")

else:

&#x20;   print(f"The Given Character {a} is Symbol...")



5.Deepak wants to know how to find whether the year is leap year or not.could you please help him to find the year is leap year or not. - A century year is a year ending with 00. A century year is a leap year only if it is divisible by 400. - A leap year (except a century year) can be identified if it is exactly divisible by 4. - A century year should be divisible by 4 and 100 both. - A non-century year should be divisible only by 4.



Input Format



input consists of integer

Constraints



No Constraints



Output Format



execute the statemene whether the given year is leap or not.

Sample Input 0



1900

Sample Output 0



The Given Year 1900 is Not a Leap Year.

Sample Input 1



2000

Sample Output 1



The Given Year 2000 is a Leap Year.

Sample Input 2



2015

Sample Output 2



The Given Year 2015 is Not a Leap Year.



PROGRAM:

a=int(input())

if(a%4==0):

&#x20;   if(a%100==0):

&#x20;       if(a%400==0):

&#x20;           print(f"The Given Year {a} is a Leap Year.")

&#x20;       else:

&#x20;           print(f"The Given Year {a} is Not a Leap Year.")

&#x20;   else:

&#x20;       print(f"The Given Year {a} is a Leap Year.")

else:

&#x20;   print(f"The Given Year {a} is Not a Leap Year.")



6.Maya wants to know how to find whether the alphabet is Vowel or Consonant.could you please help her to find the alphabet is Vowel or Consonant.



Input Format



input consists of one Character.

Constraints



No Constraints



Output Format



print whether the character is Vowel or Consonant or Invalid Input.

Sample Input 0



A

Sample Output 0



The Character A is Vowel

Sample Input 1



B

Sample Output 1



The Character B is Consonant

Sample Input 2



u

Sample Output 2



The Character u is Vowel

Sample Input 3



9

Sample Output 3



Invalid Input



PROGRAM:

a=input()

if(a in "aeiouAEIOU"):

&#x20;   print(f"The Character {a} is Vowel")

elif(a in"0123456789"):

&#x20;   print("Invalid Input")

else:

&#x20;   print(f"The Character {a} is Consonant")



7.Kumar wants to learn how the calculators are working.so he is trying to implements the calculator program.could you please help him to implements the program. - Addition - Subtraction - Multiplication - Division - Modulo



Input Format



First input consists of integer.

Second input consists of integer.

third input consists of character.

Constraints



No Constraints



Output Format



print the calculation Value.

if the symbol is not the arithmetic operator,print the statement is "Invalid Input".

Sample Input 0



3

4

\+

Sample Output 0



Addition of two number is 7.0

Sample Input 1



7

3

\-

Sample Output 1



Subtraction of two number is 4.0

Sample Input 2



13

2

/

Sample Output 2



Division of two number is 6.5



PROGRAM:

a=int(input())

b=int(input())

c=input()

if(c=="+"):

&#x20;   print(f"Addition of two number is {(a+b):.1f}")

elif(c=="-"):

&#x20;   print(f"Subtraction of two number is {(a-b):.1f}")

elif(c=="/"):

&#x20;   print(f"Division of two number is {(a/b):.1f}")

elif(c=="\*"):

&#x20;   print(f"Multiplication of two number is {(a\*b):.1f}")

elif(c=="%"):

&#x20;   print(f"Modulo of two number is {(a%b):.1f}")

else:

&#x20;   print("Invalid Input")



8\.**Riya wants to find the greatest of three numbers.could you please help her to find the greatest of three numbers that implements in programming.**



**Input Format**



**Input consists of three integer.**

**Constraints**



**No Constraints**



**Output Format**



**print the greatest of three Number.**

**Sample Input 0**



**10**

**20**

**30**

**Sample Output 0**



**Number3 is maximum with value of 30.0**

**Sample Input 1**



**5**

**6**

**6**

**Sample Output 1**



**Number3 is maximum with value of 6.0**

**Sample Input 2**



**7**

**8**

**5**

**Sample Output 2**



**Number2 is maximum with value of 8.0**



PROGRAM:

a=int(input())

b=int(input())

c=int(input())

if(a>b and a>c):

&#x20;   print(f"Number1 is maximum with value of {a:.1f}")

elif(b>c):

&#x20;   print(f"Number2 is maximum with value of {b:.1f}")

else:

&#x20;   print(f"Number3 is maximum with value of {c:.1f}")



9\.**Maya wants to know how the Numbers are converted to string in the program.could you please help her to implements the program.**



**Input Format**



**input consists of one integer**

**Constraints**



**Given N is greater than 0 and lesser than 9**

**Output Format**



**print the number into string type.**

**Sample Input 0**



**0**

**Sample Output 0**



**Integer is 0 and String is Zero**

**Sample Input 1**



**2**

**Sample Output 1**



**Integer is 2 and String is Two**

**Sample Input 2**



**10**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

if(a<0 or a>9):

&#x20;   print("Invalid Input")

else:

&#x20;   if(a==0):

&#x20;       print(f"Integer is 0 and String is Zero")

&#x20;   elif(a==1):

&#x20;       print(f"Integer is 1 and String is One")

&#x20;   elif(a==2):

&#x20;       print(f"Integer is 2 and String is Two")

&#x20;   elif(a==3):

&#x20;       print(f"Integer is 3 and String is Three")

&#x20;   elif(a==4):

&#x20;       print(f"Integer is 4 and String is Four")

&#x20;   elif(a==5):

&#x20;       print(f"Integer is 5 and String is Five")

&#x20;   elif(a==6):

&#x20;       print(f"Integer is 6 and String is Six")

&#x20;   elif(a==7):

&#x20;       print(f"Integer is 7 and String is Seven")

&#x20;   elif(a==8):

&#x20;       print(f"Integer is 8 and String is Eight")

&#x20;   elif(a==9):

&#x20;       print(f"Integer is 9 and String is Nine")



10\.**College Management wants to separate the eligible students for their placement.so find the eligible students for the placement.**



**Notes:-**



**- If the students has 1 arrear and the cpga is above 70 - They are eligible for Placement.**

**- If the students has 1 or 2 arrear and the cpga is above 75 -They are eligible for Placement.**

**- Remaining students aren't eligible for Placement.**

**Input Format**



**input consists of one String and two integer.**

**Constraints**



**No Constraints**



**Output Format**



**print the statement "Eligible for Placement" or "Not Eligible for Placement".**

**Sample Input 0**



**John**

**1**

**76**

**Sample Output 0**



**Name of the Student:John**

**John is Eligible for Placement**

**Sample Input 1**



**John**

**2**

**70**

**Sample Output 1**



**Name of the Student:John**

**John is Not Eligible for Placement**



PROGRAM:

a=input()

b=int(input())

c=int(input())

print(f"Name of the Student:{a}")

if(b==1 and c>70):

&#x20;   print(f"{a} is Eligible for Placement")

elif(b==2 and c>75):

&#x20;   print(f"{a} is Eligible for Placement")

else:

&#x20;   print(f"{a} is Not Eligible for Placement")



11\.**Seela wants to find whether the given number is even or odd with in the range of 1 to 100.Could you please help her to find it.**



**Input Format**



**Input Consists of Integer**



**Constraints**



**N value is 1 to 100**



**Output Format**



**If the given number is even, Print the Statement based on the test case. If the given number is odd,Print the statement based on the test case. If the given number is not upto the constraints,Print the statement as "Invalid Input".**



**Sample Input 0**



**18**

**Sample Output 0**



**The Given Number 018 is Even.**

**Sample Input 1**



**7**

**Sample Output 1**



**The Given Number 007 is Odd.**

**Sample Input 2**



**200**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

if(a<0 or a>100):

&#x20;   print("Invalid Input")

else:

&#x20;   if(a%2==0):

&#x20;       print(f"The Given Number {a:03d} is Even.")

&#x20;   else:

&#x20;       print(f"The Given Number {a:03d} is Odd.")



12\.**Revenue can be calculated as the selling price of the product times the quantity sold,**



**i.e. revenue = price × quantity.** 

**Write a program that asks the user to enter product price and quantity and then calculate the revenue. If the revenue is more than 5000 a discount is 10% offered. Program should display the discount and net revenue.**



**Input Format**



**First input consists of price Second input consists of quantity**



**Constraints**



**No Constraints**



**Output Format**



**Display the value of Discount and revenue**



**Sample Input 0**



**2000**

**45**

**Sample Output 0**



**The discount is Rs.9000.00**

**The net revenue is Rs.81000.00**

**Sample Input 1**



**3000**

**2**

**Sample Output 1**



**The discount is Rs.600.00**

**The net revenue is Rs.5400.00**

**Sample Input 2**



**1500**

**2**

**Sample Output 2**



**The discount is Rs.0**

**The net revenue is Rs.3000.00**



PROGRAM:

a=int(input())

b=int(input())

c=a\*b

if(c>5000):

&#x20;   d=c/10

&#x20;   print(f"The discount is Rs.{d:.2f}")

&#x20;   print(f"The net revenue is Rs.{(c-d):.2f}")

else:

&#x20;   print(f"The discount is Rs.0")

&#x20;   print(f"The net revenue is Rs.{c:.2f}")



13\.**In a theater, there is a discount scheme announced where one gets a 10% discount on the total cost of tickets when there is a bulk booking of more than 20 tickets, and a discount of 2% on the total cost of tickets if a special coupon card is submitted. Develop a program to find the total cost as per the scheme. The cost of the k class ticket is Rs.75 and q class is Rs.150. Refreshments can also be opted by paying an additional of Rs. 50 per member.**



**\*\*Hint: \*\*k and q and You have to book minimum of 5 tickets and maximum of 40 at a time. If fails display “Minimum of 5 and Maximum of 40 Tickets”. If circle is given a value other than ‘k’ or ‘q’ the output should be “Invalid Input”.**



**The ticket cost should be printed exactly to two decimal places.**



**Input Format**



**First input consist of no of tickets second input consists of refreshment Third input consist of coupon Forth input consist of ticket type**



**Constraints**



**No Constraints**



**Output Format**



**Execute the price of the tickects and the statements.**



**Sample Input 0**



**15**

**y**

**y**

**k**

**Sample Output 0**



**Ticket cost:1852.50**

**Sample Input 1**



**45**

**y**

**y**

**k**

**Sample Output 1**



**Minimum of 5 and Maximum of 40 tickets**

**Sample Input 2**



**12**

**y**

**y**

**b**

**Sample Output 2**



**Invalid Input**

PROGRAM:

a=int(input())

b=input()

c=input()

d=input()

if(d not in "kq"):

&#x20;   print("Invalid Input")

elif(a<5 or a>40):

&#x20;   print("Minimum of 5 and Maximum of 40 tickets")

else:

&#x20;   if(d=="k"):

&#x20;       e=a\*75

&#x20;       if(a>20):

&#x20;           if(b=="y"):

&#x20;               e=e-(e\*12/100)

&#x20;           else:

&#x20;               e=e-(e/10)

&#x20;       else:

&#x20;           if(b=="y"):

&#x20;               e=e-(e\*2/100)

&#x20;       if(c=="y"):

&#x20;           e+=a\*50

&#x20;       print(f"Ticket cost:{e:.2f}")

&#x20;   else:

&#x20;       e=a\*150

&#x20;       if(a>20):

&#x20;           if(b=="y"):

&#x20;               e=e-(e\*12/100)

&#x20;           else:

&#x20;               e=e-(e/10)

&#x20;       else:

&#x20;           if(b=="y"):

&#x20;               e=e-(e\*2/100)

&#x20;       if(c=="y"):

&#x20;            e+=a\*50

&#x20;       print(f"Ticket cost:{e:.2f}")



14\.**A triangle is valid if the sum of all the three angles is equal to 180 degrees. Write a program that asks the user to enter three integers as angles and check whether a triangle is valid or not.**



**Input Format**



**Inputs consist of angle1,angle2 and angle3.**



**Constraints**



**No Constraints**



**Output Format**



**Display the statement based on the testcase.**



**Sample Input 0**



**67**

**45**

**44**

**Sample Output 0**



**Triangle is not valid**

**Sample Input 1**



**49**

**50**

**81**

**Sample Output 1**



**Triangle is valid**



PROGRAM:

a=int(input())

b=int(input())

c=int(input())

if((a+b+c)==180):

&#x20;   print("Triangle is valid")

else:

&#x20;   print("Triangle is not valid")



15\.**Write a program to calculate the fuel consumption of your truck.The program should ask the user to enter the quantity of diesel to fill up the tank and the distance covered till the tank goes dry.Calculate the fuel consumption and display it in the format (liters per 100 kilometers).**



**Convert the same result to the U.S. style of miles per gallon and display the result. If the quantity or distance is zero or negative display ” is an Invalid Input”.**



**\[Note: The US approach of fuel consumption calculation (distance / fuel) is the inverse of the European approach (fuel / distance ). Also note that 1 kilometer is 0.6214 miles, and 1 liter is 0.2642 gallons.]**



**The result should be with two decimal place.To get two decimal place refer the below-mentioned print statement :**



**float cost=670.23;**



**System.out.printf(“You need a sum of Rs.%.2f to cover the trip”,cost);**



**Input Format**



**Example: Sample Input 1:**



**Enter the no of liters to fill the tank 20**



**Enter the distance covered 150**



**Constraints**



**quantity or distance is non-negative values.**



**Output Format**



**Sample Output 1:**



**Liters/100KM 13.33**



**Miles/gallons 17.64**



**Explanation:**



**For 150 KM fuel consumption is 20 liters,**

**Then for 100 KM fuel consumption would be (20/150)\*100=13.33,**

**Distance is given in KM, we have to convert it to miles (150\*0.6214)=93.21,**

**Fuel consumption is given in liters, we have to convert it to gallons (20\*0.2642)=5.284,**

**Then find (miles/gallons)=(93.21/5.284)=17.64**

**Sample Input 0**



**23**

**12**

**Sample Output 0**



**Liters/100KM**

**191.67**

**Miles/gallons**

**1.23**

**Sample Input 1**



**23**

**-2**

**Sample Output 1**



**Invalid Input**

**Sample Input 2**



**-21**

**13**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=float(input())

b=float(input())

if(a<=0 or b<=0):

&#x20;   print("Invalid Input")

else:

&#x20;   c=(a/b)\*100

&#x20;   d=(b\*0.6214)/(a\*0.2642)

&#x20;   print("Liters/100KM")

&#x20;   print("{:.2f}".format(c))

&#x20;   print("Miles/gallons")

&#x20;   print("{:.2f}".format(d))



16\.**On one fine Sunday, Sita and Radha decided to solve puzzles. Sita asked Radha to solve her puzzle. Sita gave the puzzle on time. She gave Radha the number of hours, number of minutes and number of seconds as input. With the given input, Radha should find out the total number of hours, the total number of minutes and the total number of seconds. Help Radha by writing a program for this. For example, the input given by Sita is 1, 70, 5. Now, 70 minutes is equal to 1 hour 10 minutes. So the output will be Total number of hour(s) is 2 Total number of minutes is 10 Total number of seconds is 5**



**Input Format**



**Input consists of three integers.**

**First input corresponds to the number of hours.**

**Second input corresponds to the number of minutes.**

**Third input corresponds to the number of seconds.**

**Constraints**



**No Constraints**



**Output Format**



**Execute the Time, Minutes and Second**



**Sample Input 0**



**1**

**15**

**10**

**Sample Output 0**



**Total Number of hours is 1**

**Total Number of minutes is 15**

**Total Number of seconds is 10**

**Sample Input 1**



**1**

**50**

**120**

**Sample Output 1**



**Total Number of hours is 1**

**Total Number of minutes is 52**

**Total Number of seconds is 0**



PROGRAM:

a=int(input())

b=int(input())

c=int(input())

d=a+(b//60)+(c//3600)

print(f"Total Number of hours is {d}")

print(f"Total Number of minutes is {(b%60+(c//60)%60)}")

print(f"Total Number of seconds is {c%60}")



17\.**FOE college wants to recognize the department which has succeeded in getting the maximum number of placements for this academic year. The departments that have participated in the recruitment drive are CSE,ECE, MECH. Help the college find the department getting maximum placements. Check for all the possible output given in the sample snapshot**



**Note : If any input is negative, the output should be “Input is Invalid”. If all department has equal number of placements, the output should be “None of the department has got the highest placement”.**



**Input Format**



**Get input from the user for the no of students placed in the year.**



**Constraints**



**No constraints**



**Output Format**



**Find the highest placement record**



**Sample Input 0**



**102**

**90**

**77**

**Sample Output 0**



**Highest Placement:**

**CSE**

**Sample Input 1**



**0**

**0**

**0**

**Sample Output 1**



**None of the department has got the highest placement**

**Sample Input 2**



**65**

**56**

**65**

**Sample Output 2**



**Highest Placement:**

**CSE**

**MECH**

**Sample Input 3**



**45**

**-23**

**-12**

**Sample Output 3**



**Input is Invalid**



PROGRAM:

a=int(input())

b=int(input())

c=int(input())

if(a<0 or b<0 or c<0):

&#x20;   print("Input is Invalid")

elif(a==0 and b==0 and c==0):

&#x20;   print("None of the department has got the highest placement")

else:

&#x20;   print("Highest Placement:")

&#x20;   if(a>b and a>c):

&#x20;       print("CSE")

&#x20;   elif(b>a and b>c):

&#x20;       print("ECE")

&#x20;   elif(c>a and c>b):

&#x20;       print("MECH")

&#x20;   elif(a==b and a>c):

&#x20;       print("CSE")

&#x20;       print("ECE")

&#x20;   elif(a==c and a>b):

&#x20;       print("CSE")

&#x20;       print("MECH")

&#x20;   else:

&#x20;       print("ECE")

&#x20;       print("MECH")









