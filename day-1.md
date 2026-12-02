1\.**Write a program to execute the statement of given input.**



**Input Format**



**input consist of string**

**Constraints**



**No Constraints**



**Output Format**



**executes the given string input**

**Sample Input 0**



**welcome to c programming language**

**Sample Output 0**



**welcome to c programming language**



program:

a=input()

print(a)



2\.**Write a program to execute the datas with the statement.**

**Input Format**

**first input corresponds to integer**

**second input corresponds to float**

**third input corresponds to char**

**fourth input correspond to string**

**fifth input correspond to String**

**Constraints**

**No Constraints**

**Output Format**

**execute the user inputs with the statemets**

**Sample Input 0**

**23**

**45.56**

**A**

**hello**

**hello world**

**Sample Output 0**

**Integer is 23**

**Float is 45.56**

**Character is A**

**Strings are hello and hello world**



program:

a=int(input())

b=float(input())

c=str(input())

d=str(input())

e=str(input())

print("Integer is",a)

print("Float is",b)

print("Character is",c)

print("Strings are",d,"and",e)



3\.**Write the program to execute conversion of other datatype.**



**Input Format**



**input corresponds to the integer**

**Constraints**



**No constraints**



**Output Format**



**output corresponds to the ASCII values(character)**

**Sample Input 0**



**68**

**Sample Output 0**



**D**

**Sample Input 1**



**111**

**Sample Output 1**



**o**

program:

a=int(input())

print(chr(a))



4\.**write the program to execute the decimal values.**



**Input Format**



**input consists of float**

**Constraints**



**No Constraints**



**Output Format**



**execute the float values depends on the sample ouput.**

**Sample Input 0**



**34.12345**

**Sample Output 0**



**34.12345**

**34.1235**

**34.123**

**34.12**

**34.1**

**34**

**Sample Input 1**



**56.67897**

**Sample Output 1**



**56.67897**

**56.6790**

**56.679**

**56.68**

**56.7**

**56**



program:

a=float(input())

print(a)

print(f"{a:.4f}")

print(f"{a:.3f}")

print(f"{a:.2f}")

print(f"{a:.1f}")

print(int(a))



5\.**Diya wants to know how the decimal digit values are performing in programming.could you please help her to learn the decimal formatting.**



**Input Format**



**input consists of float**

**Constraints**



**No Constraints**



**Output Format**



**execute the values depends on the sample output format.**

**Sample Input 0**



**45.3456**

**Sample Output 0**



**45.34**

**45.35**



program:

a=float(input())

print((int(a\*100))/100)

print(f"{a:.2f}")



6\.**kumar wants to know how the math functions are working in programming.could you please help him to write the program.**



**Input Format**



**First input corresponds to float is for floor,ceil and round**

**second input corresponds to integer is for sqrt value**

**third input corresponds to integer is for base value**

**fourth input corresponds to integer is for power value**

**Constraints**



**No Constraints**



**Output Format**



**execute the values depends on the sample output format.**

**Sample Input 0**



**67.6734**

**16**

**5**

**2**

**Sample Output 0**



**67**

**68**

**68**

**4**

**25**



program:

import math

a=float(input())

b=int(input())

c=int(input())

d=int(input())

print(math.floor(a))

print(math.ceil(a))

print(round(a))

print(int(math.sqrt(b)))

print(int(math.pow(c,d)))



7\.**Write a program for a warehouse inventory system that reads five specific attributes of a product from standard input and generates a formatted inventory tag. Ensure your program properly handles the input buffer when transitioning from reading single tokens/primitives to reading full lines of text.**



**Input Format**



**Read the following five inputs in exact order, each on a tab line: 1. First input (int): Student Roll Number. 2. Second input (float): Student CGPA (Grade Point Average). 3. Third input (char): Student Section (a single uppercase letter). 4. Fourth input (String): Student First Name (a single word without spaces). 5. Fifth input (String): Student Address or Full Course Name (a multi-word string containing spaces).**



**Constraints**



**No**



**Output Format**



**Based on the excepted output**



**Sample Input 0**



**101 29.99 A    Logitech WirelessOpticalMouse**

**Sample Output 0**



**\[TAG-101-A] Logitech: WirelessOpticalMouse ($29.9)**



program:

a,b,c,d,e=input().split()

a=int(a)

b=float(b)

print(f"\[TAG-{a}-{c}] {d}: {e} (${b})")



8\.**Write the program to find the sqrt root value of two integer data and the data into float format.**



**Input Format**



**Two Integer**



**Constraints**



**No**



**Output Format**



**Based on the excepted output.**



**Sample Input 0**



**3 4**

**Sample Output 0**



**1.73 2.00**



program:

import math

a,b=map(int,input().split())

c=math.sqrt(a) 

d=math.sqrt(b)

print(f"{c:.2f} {d:.2f}")

