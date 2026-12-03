1\.**Riya wants to find the sum of range values. could you please help her to implements the program.**



**Input Format**



**input consists of two integer**

**Constraints**



**No Constraints**



**Output Format**



**print the sum of range values.**

**Sample Input 0**



**1**

**5**

**Sample Output 0**



**The sum of Range value from 1 to 5 is 15.0**

**Sample Input 1**



**5**

**10**

**Sample Output 1**



**The sum of Range value from 5 to 10 is 45.0**



PROGRAM:

a=int(input())

b=int(input())

sum=0

for i in range(a,b+1):

&#x20;   sum+=i

print(f"The sum of Range value from {a} to {b} is {sum:.1f}")



2\.**Seela wants to find the sum of even and odd numbers in the between range values.could you please help her to implements the program.**



**Input Format**



**Input consists of two integer.**

**Constraints**



**Given N is greater than 1 and lesser than 100.**



**Output Format**



**Print the sum of even num and odd num.**

**Sample Input 0**



**3**

**9**

**Sample Output 0**



**The Even Sum value is 18.00**

**The Odd Sum value is 24.00**

**Sample Input 1**



**11**

**23**

**Sample Output 1**



**The Even Sum value is 102.00**

**The Odd Sum value is 119.00**

**Sample Input 2**



**100**

**200**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

b=int(input())

c=0

d=0

if(a<1 or b<1 or a>99 or b>99):

&#x20;   print("Invalid Input")

else:

&#x20;   for i in range(a,b+1):

&#x20;       if(i%2==0):

&#x20;           c+=i

&#x20;       else:

&#x20;           d+=i

&#x20;   print(f"The Even Sum value is {c:.2f}")

&#x20;   print(f"The Odd Sum value is {d:.2f}")



3\.**The program to find if the given numbers are Friendly pairs or not (Amicable or not) is discussed here. Friendly Pairs are two or more numbers with a common abundance.**



**For example,6 and 28 are Friendly Pairs.**



&#x20;   **(Sum of divisors of given number1)/given number1 = (Sum of divisors of given number2)/given number2**  

**- sum of divisors for 6 is 1,2,3,6=(1+2+3+6)=12**

**- sum of divisors for 28 is 1,2,4,7,14,28=56**

**- (12/6)==(56/28).Its a Friendly Pair.**

**Input Format**



**Input consists of 2 integers.**

**Constraints**



**No Constraints**



**Output Format**



**If it is a Friendly Pair display "Friendly Pair" or displays "Not Friendly Pair".**

**Sample Input 0**



**15**

**25**

**Sample Output 0**



**The Given Number 15 and 25 are Friendly Pairs.**

**Sample Input 1**



**8**

**30**

**Sample Output 1**



**The Given Number 8 and 30 are Not Friendly Pairs.**



PROGRAM:

a=int(input())

b=int(input())

sum1=0

sum2=0

for i in range(1,a+1):

&#x20;   if(a%i==0):

&#x20;       sum1+=i

for i in range(1,b+1):

&#x20;   if(b%i==0):

&#x20;       sum2+=i

if(sum1//a==sum2//b):

&#x20;   print(f"The Given Number {a} and {b} are Friendly Pairs.")

else:

&#x20;   print(f"The Given Number {a} and {b} are Not Friendly Pairs.")



4\.**A factorial is the product of all the natural numbers less than or equal to the given number n.Sheela wants to know how its working in programming.**



**For Example,**



&#x20;   **The factorial of 6 is 6 \* 5 \* 4 \* 3 \* 2 \* 1 which is 720.**

**could you please help her to write the program to find the factorial of a number.**



**Input Format**



**Input consists of one integer**

**Constraints**



**Given N is non Negative values.**



**Output Format**



**print the factorial Values**

**Sample Input 0**



**5**

**Sample Output 0**



**The Factorial of 5 is 120**

**Sample Input 1**



**6**

**Sample Output 1**



**The Factorial of 6 is 720**

**Sample Input 2**



**-4**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

b=a

f=1

if(a<0):

&#x20;   print("Invalid Input")

else:

&#x20;   while(a>1):

&#x20;       f\*=a

&#x20;       a-=1

&#x20;   print(f"The Factorial of {b} is {f}")



5\.**Veena wants know to whether the given number is perfect number or not.could you please help her to find it and implements in program.**



**If the Sum of proper factor is equals to the given number,its a perfect number.**

**For example,Proper factor of 6 is 1,2,3=>(1+2+3)=6**



&#x20;   **sum of factor is 6 and the given number is also 6 so its a perfect number.**

**Input Format**



**integer consists of one integer.**

**Constraints**



**Given N is Non Negative Numbers**



**Output Format**



**Execute the statement "Perfect Number" or "Not Perfect Number".**

**Sample Input 0**



**6**

**Sample Output 0**



**The Number 6.0 is a Perfect Number.**

**Sample Input 1**



**10**

**Sample Output 1**



**The Number 10.0 is a Not Perfect Number.**

**Sample Input 2**



**-1**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

sum=0

if(a<0):

&#x20;   print("Invalid Input")

else:

&#x20;   for i in range(1,int((a/2)+1)):

&#x20;       if(a%i==0):

&#x20;           sum+=i

&#x20;   if(sum==a):

&#x20;       print(f"The Number {a:.1f} is a Perfect Number.")

&#x20;   else:

&#x20;       print(f"The Number {a:.1f} is a Not Perfect Number.")



6\.**Sanjay wants to know whether the user input is Automorphic number or not.**



**For example,**



&#x20;   **The Automorphic number is square of the number ends with the Same number.** 

&#x20;   **Square of 5 is 25,its ends with the value of 5.**

&#x20;   **so the number 5 is Automorphic Number.**

**could you please help him to find it and implements in program.**



**Input Format**



**Input consists of one integer**

**Constraints**



**Given N is greater than 1 and lesser than 9.**



**Output Format**



**Print the statement whether the given number is "Automorphic Number" or "Not Automarphic Number".**

**Sample Input 0**



**5**

**Sample Output 0**



**The Number 5.0 is Automorphic Number**

**Sample Input 1**



**9**

**Sample Output 1**



**The Number 9.0 is Not Automorphic Number**

**Sample Input 2**



**12**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

if(a<1 or a>9):

&#x20;   print("Invalid Input")

else:

&#x20;   if(((a\*a)%10)==a):

&#x20;       print(f"The Number {a:.1f} is Automorphic Number")

&#x20;   else:

&#x20;       print(f"The Number {a:.1f} is Not Automorphic Number")



7\.**Riya wants to clear the logical Reasoning in the Placement.she has a doubt in the topic of series number.She didn't to how to execute the series number and how to calculate it.Could you please help her to implements the program.**



**Input Format**



**input consists of one integer.**

**Constraints**



**No Constraints**



**Output Format**



**Execute the series of numbers.**

**Sample Input 0**



**5**

**Sample Output 0**



**Number series from 1 to 5 is 1 3 6 10 15**

**Sample Input 1**



**6**

**Sample Output 1**



**Number series from 1 to 6 is 1 3 6 10 15 21**



PROGRAM:

a=int(input())

j=1

print(f"Number series from 1 to {a} is ",end="")

for i in range(1,a+1):

&#x20;   print(j,end=" ")

&#x20;   j+=i+1



8\.**Riya wants to clear the logical Reasoning in the Placement.she has a doubt in the topic of series number.She didn't to how to execute the series number and how to calculate it.Could you please help her to implements the program.**



**Input Format**



**input consists of one integer.**

**Constraints**



**No Constraints**



**Output Format**



**Execute the series of numbers.**

**Sample Input 0**



**5**

**Sample Output 0**



**Number series from 1 to 5 is 2 4 6 8 10**

**Sample Input 1**



**6**

**Sample Output 1**



**Number series from 1 to 6 is 2 4 6 8 10 12**



PROGRAM:

a=int(input())

j=2

print(f"Number series from 1 to {a} is ",end="")

for i in range(a):

&#x20;   print(j,end=" ")

&#x20;   j+=2



9\.**Riya wants to clear the logical Reasoning in the Placement.she has a doubt in the topic of series number.She didn't to how to execute the series number and how to calculate it.Could you please help her to implements the program.**



**Input Format**



**Input consists of one integer.**

**Constraints**



**No Constraints**



**Output Format**



**Execute the series of numbers.**

**Sample Input 0**



**5**

**Sample Output 0**



**Number series from 1 to 5 is 2 3 4 6 6**

**Sample Input 1**



**8**

**Sample Output 1**



**Number series from 1 to 8 is 2 3 4 6 6 9 8 12**



PROGRAM:

a=int(input())

print(f"Number series from 1 to {a} is ",end="")

for i in range(1,a+1):

&#x20;   if(i%2==0):

&#x20;       print(i+i//2,end=" ")

&#x20;   else:

&#x20;       print(i+1,end=" ")



10\.**Write a program to check whether a given number is Neon number or not.**



**Note-A neon number is a number where the sum of digits of square of the number is equal to the number. The task is to check and print neon numbers in a range. sum of the digits of the square is 9. + 4 + 4) which is not equal to 12**



**Input Format**



**Input consists of Single Integer.**



**Constraints**



**Given inputs between the range of 1 to 9**



**Output Format**



**If the Conditions is true Print the Statement depends on the testcases. If the Condidtions is false Print the statement depends on the testcases. If the input is not upto the range Print the statement "Invalid Input".**



**Sample Input 0**



**6**

**Sample Output 0**



**0006 is not a Neon Number.**

**Sample Input 1**



**9**

**Sample Output 1**



**009 is a Neon Number.**

**Sample Input 2**



**23**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

if(a<1 or a>9):

&#x20;   print("Invalid Input")

else:

&#x20;   b=a\*a

&#x20;   if((b%10)+((b//10)%10)==a):

&#x20;       print(f"{a:03d} is a Neon Number.")

&#x20;   else:

&#x20;       print(f"{a:04d} is not a Neon Number.")



11\.**Given a pair of positive integers m and n, write a program to smartly affix zeroes, while printing the numbers from m to n.**



**Input Format**



**Input consists of two integers.**



**Constraints**



**(m < n; 0 < m < 999; 1 < n < = 999),**



**Output Format**



**Execute the range value, and add it with affix zeros(depending on the digit's range values)**



**Sample Input 0**



**9**

**100**

**Sample Output 0**



**009 010 011 012 013 014 015 016 017 018 019 020 021 022 023 024 025 026 027 028 029 030 031 032 033 034 035 036 037 038 039 040 041 042 043 044 045 046 047 048 049 050 051 052 053 054 055 056 057 058 059 060 061 062 063 064 065 066 067 068 069 070 071 072 073 074 075 076 077 078 079 080 081 082 083 084 085 086 087 088 089 090 091 092 093 094 095 096 097 098 099 100**

**Sample Input 1**



**5**

**10**

**Sample Output 1**



**05 06 07 08 09 10**



PROGRAM:

a=int(input())

b=int(input())

if(a<b and 0<a and a<999 and 1<b and b<999):

&#x20;   for i in range(a,b+1):

&#x20;       if(b%100==0):

&#x20;           print(f"{i:03d}",end=" ")

&#x20;       elif(b<10):

&#x20;           print(f"{i}",end=" ")

&#x20;       else:

&#x20;           print(f"{i:02d}",end=" ")

else:

&#x20;   print("Invalid Input")



12\.**To speed up his composition of generating unpredictable rhythms, Blue Bandit wants the list of prime numbers available in a range of numbers. Can you help him out?**



**Write a program to print all prime numbers in the interval \[a,b] (a and b, both inclusive).**



**Note**



**Input 1 should be lesser than Input 2. Both the inputs should be positive. Range must always be greater than zero. If any of the condition mentioned above fails, then display “Provide valid input” Use a minimum of one for loop and one while loop**



**Input Format**



**Get to integer value from the user**



**Constraints**



**No Constraints**



**Output Format**



**Execute the prime series**



**Sample Input 0**



**34**

**78**

**Sample Output 0**



**37 41 43 47 53 59 61 67 71 73**

**Sample Input 1**



**33**

**11**

**Sample Output 1**



**Provide valid input**



PROGRAM:

a=int(input())

b=int(input())

if(a>b or a<1 or b<1):

&#x20;   print("Provide valid input")

else:

&#x20;   for i in range(a,b+1):

&#x20;       c=0

&#x20;       while(c<=2):

&#x20;           for j in range(1,i+1):

&#x20;               if(i%j==0):

&#x20;                   c+=1

&#x20;           if(c==2):

&#x20;               print(i,end=" ")



13\.**The rules for generating Collatz Sequence are:**



**If n is even: n = n / 2**

**If n is odd: n = 3n + 1**

**For example, if the starting number is 5 the sequence is:**



**5 -> 16 -> 8 -> 4 -> 2 -> 1**

**It has been proved that for almost all integers, the repeated application of the above rule will result in a sequence that ends at 1.**



**Given a positive integer, write a program to print this sequence and the number of times this rule needs to be applied in order to reach 1.**



**Input Format**



**Input consists of a positive integer.**



**Constraints**



**No Constraints**



**Output Format**



**Print the numbers in the sequence, one per line and finally print the number of times the rule has to be applied in order to reach 1.**



**Sample Input 0**



**5**

**Sample Output 0**



**Enter a number**

**5**

**16**

**8**

**4**

**2**

**1**

**count:5**

**Sample Input 1**



**6**

**Sample Output 1**



**Enter a number**

**6**

**3**

**10**

**5**

**16**

**8**

**4**

**2**

**1**

**count:8**



PROGRAM:

print("Enter a number")

n=int(input())

c=0

print(n)

while(n>1):

&#x20;   if(n%2==0):

&#x20;       n=int(n/2)

&#x20;   else:

&#x20;       n=int((3\*n)+1)

&#x20;   print(n)

&#x20;   c+=1

print(f"count:{c}")



14\.**Write the program to calculate the sum of the Fibonacci series between the range of the two values. The n is the start of the range value and m is the end of the range value. Finally, return the sum of the range value of the Fibonacci Series.**



**Input Format**



**Input consists of two integers.**



**Constraints**



**N is greater than equal to one and lesser than equal to 20**



**M is greater than equal to one and lesser than equal to 20**



**Output Format**



**The sum of the range value.**



**If the constraints are more than the input print the statement is "Invalid Input".**



**Sample Input 0**



**3**

**5**

**Sample Output 0**



**The Sum of Fibonacci value is 6.0**

**Sample Input 1**



**11**

**15**

**Sample Output 1**



**The Sum of Fibonacci value is 898.0**

**Sample Input 2**



**22**

**23**

**Sample Output 2**



**Invalid Input**



PROGRAM:

a=int(input())

b=int(input())

if(a<1 or a>20 or b<1 or b>20):

&#x20;   print("Invalid Input")

else:

&#x20;   c=0

&#x20;   d=1

&#x20;   sum=0

&#x20;   for i in range(2,b+1):

&#x20;       e=c+d

&#x20;       c=d

&#x20;       d=e

&#x20;       if(i>=a):

&#x20;           sum+=c

&#x20;   print(f"The Sum of Fibonacci value is {sum:.1f}")



15\.**Given an integer N, find the smallest integer greater than N that is both a perfect square and a palindrome.**



**A perfect square is a number obtained by multiplying an integer by itself.**



**A palindrome is a number that reads the same forward and backward.**



**Print the smallest number satisfying both conditions.**



**Input Format**



**A single integer N.**



**Constraints**



**No**



**Output Format**



**Print the smallest perfect square palindrome greater than N.**



**Sample Input 0**



**500**

**Sample Output 0**



**676**

**Sample Input 1**



**100**

**Sample Output 1**



**10201**



PROGRAM:







