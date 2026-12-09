1\.**Geetha wants the know the best leaders in the given list.There is some condition to find the best leaders. Each leader has a score on their performance. Just take the score of the leader in reverse order and take the first score that compare with the other one who has the maximum score of the first one. Now take the current maximum score as the best leader score same as compared with the others.**



**Explanation: arr={16,17,4,7,3,5,2} First take the last element from the list 2,When taking the score of 2 that compare with other,5 is the maximum of 2 Now the current maximum of score is 5,When taking the score of 5 that compare with other,7 is maximum of 5. Now the current maximum of score is 7,when taking the score of 7 that compare with other,17 is maximum of 7.**



**Then finally the best Leader scores are {2,5,7,17}**



**Input Format**



**First Input corresponds as no of leaders. Second input corresponds as score of the each leader.**



**Constraints**



**No Constraints**



**Output Format**



**Find the best leaders score.**



**Sample Input 0**



**7**

**16 17 7 4 5 3 2**

**Sample Output 0**



**The Best Leaders are 2 3 5 7 17**

**Sample Input 1**



**7**

**1 9 5 3 6 2 4**

**Sample Output 1**



**The Best Leaders are 4 6 9**

**Sample Input 2**



**6**

**6 3 1 4 7 8** 

**Sample Output 2**



**The Best Leaders are 8**



PROGRAM:

x = int(input())

s = list(map(int, input().split()))

if x > 0:

&#x20;   m = s\[x - 1]

&#x20;   bl = \[m]

&#x20;   for i in range(x - 2, -1, -1):

&#x20;       if s\[i] > m:

&#x20;           m = s\[i]

&#x20;           bl.append(m)

&#x20;   print("The Best Leaders are", \*bl)



2\.**Write a program to count the number of even and odd elements in an array.**



**Input Format**



**Input consists of 1 integer and 1 array.**



**Integer corresponds to the size of the array.**



**Constraints**



**No Constraints**



**Output Format**



**The output consists of integers**



**Sample Input 0**



**3**

**1**

**2**

**3**

**Sample Output 0**



**Odd: 2**

**Even: 1**

**Sample Input 1**



**5**

**1**

**21**

**3**

**7**

**46**

**Sample Output 1**



**Odd: 4**

**Even: 1**



PROGRAM:

n = int(input())

e = 0

o = 0

for i in range(n):

&#x20;   num = int(input())

&#x20;   if num % 2 == 0:

&#x20;       e += 1

&#x20;   else:

&#x20;       o += 1

print("Odd:", o)

print("Even:", e)



3\.**Given an array arr\[], the task is to find the count of array elements whose perfect square are already present in the array. and find the sum of all the perfect square elements present in the array.**



**Input Format**



**First input Corresponds to the array size. Second input Corresponds to the array elements.**



**Constraints**



**No Constraints**



**Output Format**



**Find the count of perfect square and sum of the perfect square values.**



**Sample Input 0**



**6**

**1 2 3 4 5 9**

**Sample Output 0**



**The Perfect Square Values are 1 4 9**

**The Number of Perfect Squares are 3**

**The Sum of Perfect Square is 14**

**Sample Input 1**



**3**

**2 36 49**

**Sample Output 1**



**The Perfect Square Values are 36 49**

**The Number of Perfect Squares are 2**

**The Sum of Perfect Square is 85**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

p = \[]

count = 0

total = 0

for i in range(n):

&#x20;   num = a\[i]

&#x20;   if num >= 0:

&#x20;       root = int(num \*\* 0.5)

&#x20;       if root \* root == num:

&#x20;           p.append(num)

&#x20;           count += 1

&#x20;           total += num

print("The Perfect Square Values are", \*p)

print("The Number of Perfect Squares are", count)

print("The Sum of Perfect Square is", total)



4\.**Write a program to reverse an array.**



**Input Format**



**Input consists of 1 integer and 1 array.**



**Constraints**



**No Constraints**



**Output Format**



**The first integer corresponds to the size of the array.**



**Sample Input 0**



**5**

**1**

**2**

**3**

**4**

**5**

**Sample Output 0**



**Reversed array is:**

**5**

**4**

**3**

**2**

**1**

**Language**

**Python 3**

**More**

**1234567891011**



**Line: 11 Col: 1**



**Test against custom input**



PROGRAM:

n = int(input())

a = \[]

while len(a) < n:

&#x20;   parts = input().split()

&#x20;   for v in parts:

&#x20;       a.append(int(v))

print("Reversed array is:")

for i in range(n - 1, -1, -1):

&#x20;   print(a\[i])



5\.**Write a program to find the maximum element in an array.**



**Input Format**



**Input consists of 1 integer and 1 array. Integer corresponds to the size of the array.**



**Constraints**



**No Constraints**



**Output Format**



**Find max value in the array.**



**Sample Input 0**



**4**

**67**

**33**

**89**

**45**

**Sample Output 0**



**Max=89**

**Sample Input 1**



**7**

**9**

**14**

**23**

**2**

**11**

**4**

**6**

**Sample Output 1**



**Max=23**



PROGRAM:

n = int(input())

a = \[]

while len(a) < n:

&#x20;   parts = input().split()

&#x20;   for val in parts:

&#x20;       a.append(int(val))

m = a\[0]

for i in range(1, n):

&#x20;   if a\[i] > m:

&#x20;       m = a\[i]

print(f"Max={m}")



6\.**Pravin wants to give a surprise to his girlfriend on Valentine's Day. So he decided to give a rose to his girlfriend. He got the Valentine's surprise gift box. In that box, Each section has Multiple roses that are mentioned with some numbers. He needs to choose the best one from the gift box for his girlfriend. so the condition of choosing the rose is mentioned the rose number should be a double-digit integer and at the same time it should be a maximum number of the Integer.**



**Note - If he didnt find any roses from the box return the statement as "Roses are not Found".**



**Input Format**



**First Input Corresponds to no of rose in the box. Second Input Corresponds to numbers mentioned in each rose section.** 



**Constraints**



**No Constraints**



**Output Format**



**Find the best roses from the box to surprise her girlfriend.**



**Sample Input 0**



**6**

**9 15 6 167 55 34**

**Sample Output 0**



**The rose he chose from the box is 55**

**Sample Input 1**



**7**

**8 764 678 9 222 7 2** 

**Sample Output 1**



**Roses are not Found**



PROGRAM:

n = int(input())

a = \[]

while len(a) < n:

&#x20;   parts = input().split()

&#x20;   for val in parts:

&#x20;       a.append(int(val))

m = -1

for i in range(n):

&#x20;   num = a\[i]

&#x20;   if 10 <= num <= 99:

&#x20;       if num > m:

&#x20;           m = num

if m != -1:

&#x20;   print("The rose he chose from the box is", m)

else:

&#x20;   print("Roses are not Found")



7\.**Write the program to find the second-largest element in the array.**



**Input Format**



**Input consists of 1 integer and 1 array. Integer corresponds to the size of the array.**



**Constraints**



**No Constraints**



**Output Format**



**Find the second largest number**



**Sample Input 0**



**3**

**1**

**3**

**2**

**Sample Output 0**



**The Second Largest Number is 2**

**Sample Input 1**



**4**

**11**

**44**

**22**

**55**

**Sample Output 1**



**The Second Largest Number is 44**



PROGRAM:

n = int(input())

a = \[]

for i in range(n):

&#x20;   a.append(int(input()))

largest = a\[0]

for i in range(1, n):

&#x20;   if a\[i] > largest:

&#x20;       largest = a\[i]

second = 0

for i in range(n):

&#x20;   if a\[i] != largest and a\[i] > second:

&#x20;       second = a\[i]

print("The Second Largest Number is", second)



8\.**In this program, we will learn how to find the mean of an array. Here, we are reading N elements and finding their mean element.**



**Input Format**



**The first input consists of an array size.**



**The Second input consists of elements of an array.**



**Constraints**



**No Constraints**



**Output Format**



**Find the Mean Value of an array.**



**Sample Input 0**



**5**

**9 4 1 2 3**

**Sample Output 0**



**Mean:3.80**

**Sample Input 1**



**4**

**9 7 2 5**

**Sample Output 1**



**Mean:5.75**



PROGRAM:

n = int(input())

a = \[]

while len(a) < n:

&#x20;   parts = input().split()

&#x20;   for val in parts:

&#x20;       a.append(int(val))

total = 0

for i in range(n):

&#x20;   total += a\[i]

mean = total / n

print(f"Mean:{mean:.2f}")

print("")



9\.**Karthick decided to go to his friend's home. He has reached his friend's home Street. In that place, lots of buildings are there. Then he started to search for his friend's home. He forgot the door number. But he knows the address very well. Finally, he found his friend's home. He wants to know the door number of his friend's home address. Could you please tell me how did he find the door number of his friend's home?**



**Input Format**



**Input consists of number of buildings in that street and Door numbers for the each home. Karthick friend's home address.**



**Constraints**



**No Constraints**



**Output Format**



**If he found the home addrress after that returns the door number. If he not found the home,Return the value -1.**



**Sample Input 0**



**5**

**7 9 5 3 2**

**5**

**Sample Output 0**



**Door Number is 002-DN**

**Sample Input 1**



**7**

**8 6 5 3 2 1 7**

**2**

**Sample Output 1**



**Door Number is 004-DN**

**Sample Input 2**



**4**

**8 9 6 4**

**0**

**Sample Output 2**



**-1**



PROGRAM:

n = int(input())

a = \[]

while len(a) < n:

&#x20;   parts = input().split()

&#x20;   for val in parts:

&#x20;       a.append(int(val))

target = int(input())

fi = -1

for i in range(n):

&#x20;   if a\[i] == target:      

&#x20;       fi = i

&#x20;       break

if fi != -1:

&#x20;   print(f"Door Number is {fi:03d}-DN")

else:

&#x20;   print(-1)



10\.**Write a program to create a new array from a given array with the elements divisible by a specific number and count the number of elements divisible by a specific number in an array and find the sum of value divisible by a specific number in an array .**



**Input Format**



**First input consist of array size Second input consist of array elements. Third inpust consist of Divisor for an array elements.**



**Constraints**



**No Constraints**



**Output Format**



**Find the elements which is divisible by a specific number. Count the number of elements divisible by a specific number. find the sum of value divisible by a specific number in an array.**



**Sample Input 0**



**6**

**23 45 11 20 12 17**

**5**

**Sample Output 0**



**The elements that are divisible by 5 is 45 20**

**The Count of the value that is divisible by 5 is 2**

**The Sum of value that is divisible by 5 is 65**

**Sample Input 1**



**4**

**6 7 9 2**

**3**

**Sample Output 1**



**The elements that are divisible by 3 is 6 9**

**The Count of the value that is divisible by 3 is 2**

**The Sum of value that is divisible by 3 is 15**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

d = int(input())

divisible\_arr = \[]

count = 0

total = 0

for i in range(n):

&#x20;   if a\[i] % d == 0:

&#x20;       divisible\_arr.append(a\[i])

&#x20;       count += 1

&#x20;       total += a\[i]

print(f"The elements that are divisible by {d} is", \*divisible\_arr)

print(f"The Count of the value that is divisible by {d} is {count}")

print(f"The Sum of value that is divisible by {d} is {total}")



11\.**Write the program to replace all EVEN elements by 0 and Odd by 1 in One Dimensional Array.**



**Input Format**



**First input consists of array size and second input consist of array size.**



**Constraints**



**No Constraints.**



**Output Format**



**Replace all the even elements by 0 and replace all the odd elements by 1.**



**Sample Input 0**



**5**

**6 4 3 1 2**

**Sample Output 0**



**Before Replacement of value 0 and 1:6 4 3 1 2**

**After Replacement of value 0 and 1:0 0 1 1 0**

**Sample Input 1**



**4**

**8 4 3 2**

**Sample Output 1**



**Before Replacement of value 0 and 1:8 4 3 2**

**After Replacement of value 0 and 1:0 0 1 0**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

print("Before Replacement of value 0 and 1:", end="")

for i in range(n):

&#x20;   print(a\[i], end=" ")

print(" ")

print("After Replacement of value 0 and 1:", end="")

for i in range(n):

&#x20;   if a\[i] % 2 == 0:

&#x20;       a\[i] = 0

&#x20;   else:

&#x20;       a\[i] = 1

for i in range(n):

&#x20;   print(a\[i], end=" ")



12\.**The Pan Am 73 flight from Bombay to New York en route to Karachi and Frankfurt was hijacked by a few Palestinian terrorists at the Karachi International Airport.**



**The senior flight purser Neerja Banhot had to wither her fear and start evacuating the passengers on board. She pleaded the hijackers to release the oldest and the youngest person in the aircraft. Heeding to her plea the chief of the hijacker agreed to let go the oldest and the youngest. Given the ages of the passengers find the oldest and the youngest.**



**Input Format**



**The first line of input consists of an integer n, corresponding to the number of passengers in the aircraft.**



**The next line consists of the age of passengers separated by a space.**



**Constraints**



**No Constraints**



**Output Format**



**The output prints the youngest and oldest separated by a space.**



**Print Invalid Input if n or any one of the ages is negative.**



**Sample Input 0**



**5**

**18 17 19 12 16**

**Sample Output 0**



**Youngest=12**

**Oldest=19**

**Sample Input 1**



**7**

**67 23 44 77 24 21 56**

**Sample Output 1**



**Youngest=21**

**Oldest=77**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

if n < 0 or any(x < 0 for x in a) or len(a) != n:

&#x20;   print("Invalid Input")

else:

&#x20;   young = min(a)

&#x20;   old = max(a)

&#x20;   print("Youngest=" + str(young))

&#x20;   print("Oldest=" + str(old))



13\.**Given two strings s and goal, return true if and only if s can become goal after some number of shifts on s.**



**A shift on s consists of moving the leftmost character of s to the rightmost position.**



**For example, if s = "abcde", then it will be "bcdea" after one shift**



**Input Format**



**Example 1:**



**Input: s = "abcde", goal = "cdeab" Output: true**



**Example 2:**



**Input: s = "abcde", goal = "abced" Output: false**



**Constraints**



**1 <= s.length, goal.length <= 100 s and goal consist of lowercase English letters.**



**Output Format**



**Execute the Boolean statement.**



**Sample Input 0**



**abcde**

**cdeab**

**Sample Output 0**



**true**

**Sample Input 1**



**abcde**

**cedba**

**Sample Output 1**



**false**



PROGRAM:

s = input() 

goal = input()

if len(s) == len(goal) and goal in s + s:

&#x20;   print("true")

else:

&#x20;   print("false")



14\.**A bus stop queue has n groups of people. The i-th group from the beginning has ai people. Every 30 minutes an empty bus arrives at the bus stop, it can carry at most m people. Naturally, the people from the first group enter the bus first. Then go the people from the second group and so on. Note that the order of groups in the queue never changes. Moreover, if some group cannot fit all of its members into the current bus, it waits for the next bus together with other groups standing after it in the queue. Your task is to determine the number of buses needed to transport all n groups to the dacha countryside.**



**Input Format**



**The first line contains two integers n and m.**

**The next line contains n integers: a1, a2, ...**

**Constraints**



**1 ≤ n, m ≤ 100**

**1 ≤ ai ≤ m**

**Output Format**



**Print a single integer — the number of buses needed to transport all n groups to the dacha countryside**

**Sample Input 0**



**4** 

**3**

**2 3 2 1**

**Sample Output 0**



**3**

**Sample Input 1**



**4** 

**4**

**3 3 3 3**

**Sample Output 1**



**3**



PROGRAM:

n = int(input())

m = int(input())

a = list(map(int, input().split()))

total = 0

for i in range(n):

&#x20;   total = total + a\[i]

buses = (total + m - 1) // m

print(buses)



15\.**The stock span problem is a financial problem where we have a series of n daily price quotes for a stock and we need to calculate the span of stock’s price for all n days. The span Si of the stock’s price on a given day I is defined as the maximum number of consecutive days just before the given day, for which the price of the stock on the current day is less than or equal to its price on the given day. Now, you need to find out the span values for the given number of days and their daily prices. For example, if an array of 7 day’s prices is given as {100, 80, 60, 70, 60, 75, 85}, then the span values for corresponding 7 days are {1, 1, 1, 2, 1, 4, 6}**



**Input Format**



**Input consists of n+1 integers. The first integer corresponds to n, the number of days. The next n integers correspond to stock prices on days 1, 2…n.**



**Constraints**



**No Constraints**



**Output Format**



**The output consists of n integers that correspond to the span values.**



**Sample Input 0**



**7**

**80**

**100**

**70**

**70**

**55**

**85**

**80**

**Sample Output 0**



**1**

**2**

**1**

**2**

**1**

**4**

**1**



PROGRAM:

n = int(input())

p = \[]

for i in range(n):

&#x20;   p = p+\[int(input())]

for i in range(n):

&#x20;   span = 1

&#x20;   j = i - 1

&#x20;   while j >= 0 and p\[j] <= p\[i]:

&#x20;       span += 1

&#x20;       j -= 1

&#x20;   print(span)



16.Given 2 numbers N and K followed by N elements,print the number of repetition of K otherwise print '-1' if the element not found.



Input Format



first input consists of array size

second input consists of target value

third input consists of array elements

Constraints



No Constraints



Output Format



Execute the output of given format



Sample Input 0



6 2

1 2 3 5 8 7

Sample Output 0



0

Sample Input 1



6 2

1 2 3 2 8 7

Sample Output 1



1

Sample Input 2



7 3

1 3 3 2 8 7 3

Sample Output 2



2

Sample Input 3



7 3

1 3 3 2 8 7 3

Sample Output 3



2

Sample Input 4



8 2

1 2 3 2 8 2 3 2

Sample Output 4



3



PROGRAM:

n, k = map(int, input().split())

a = list(map(int, input().split()))

count = 0

found = 0

for i in range(n):

&#x20;   if a\[i] == k:

&#x20;       count = count + 1

&#x20;       found = 1

if found == 1:

&#x20;   print(count - 1)

else:

&#x20;   print(-1)



17\.**Airport security officials have confiscated several item of the passengers at the security check point. All the items have been dumped into a huge box (array). Each item possesses a certain amount of risk\[0,1,2]. Here, the risk severity of the items represent an array\[] of N number of integer values. The task here is to sort the items based on their levels of risk in the array. The risk values range from 0 to 2.**



**Example :1**



**Input :**



**7 -> Value of N**



**\[1,0,2,0,1,0,2]-> Element of arr\[0] to arr\[N-1], while input each element is separated by new line.**



**Output :**



**0 0 0 1 1 2 2 -> Element after sorting based on risk severity**



**Example 2:**



**input : 10 -> Value of N**



**\[2,1,0,2,1,0,0,1,2,0] -> Element of arr\[0] to arr\[N-1], while input each element is separated by a new line.**



**Output :**



**0 0 0 0 1 1 1 2 2 2 ->Elements after sorting based on risk severity.**



**Explanation: In the above example, the input is an array of size N consisting of only 0’s, 1’s and 2s. The output is a sorted array from 0 to 2 based on risk severity.**



**Input Format**



**Array size and array elements**



**Constraints**



**No Constraints**



**Output Format**



**Execute the given format output**



**Sample Input 0**



**6**

**2 2 0 0 2 1**

**Sample Output 0**



**0 0 1 2 2 2**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

for i in range(n):

&#x20;   for j in range(i + 1, n):

&#x20;       if a\[i] > a\[j]:

&#x20;           temp = a\[i]

&#x20;           a\[i] = a\[j]

&#x20;           a\[j] = temp

for i in range(n):

&#x20;   print(a\[i], end=" ")



18\.**Joseph is learning digital logic subject which will be for his next semester. He usually tries to solve unit assignment problems before the lecture. Today he got one tricky question. The problem statement is “A positive integer has been given as an input. Convert decimal value to binary representation. Toggle all bits of it after the most significant bit including the most significant bit. Print the positive integer value after toggling all bits”.**



**Explanation:**



**Binary representation of 10 is 1010. After toggling the bits(1010), will get 0101 which represents “5”. Hence output will print “5”.**

**Input Format**



**Input :**



**10 -> Integer**



**Constraints**



**No Constraints**



**Output Format**



**Output :**



**5 -> result- Integer**



**Sample Input 0**



**10**

**Sample Output 0**



**5**



PROGRAM:

n = int(input())

binary = bin(n)\[2:]

result = 0

for i in range(len(binary)):

&#x20;   if binary\[i] == '0':

&#x20;       result = result \* 2 + 1

&#x20;   else:

&#x20;       result = result \* 2

print(result)



19\.**Given an integer array Arr of size N the task is to find the count of elements whose value is greater than all of its prior elements.**



**Note : 1st element of the array should be considered in the count of the result.**



**Example 1:**



**Input**



**5 -> Value of N, represents size of Arr**



**7-> Value of Arr\[0]**



**4 -> Value of Arr\[1]**



**8-> Value of Arr\[2]**



**2-> Value of Arr\[3]**



**9-> Value of Arr\[4]**



**Output :**



**3**



**Example 2:**



**5 -> Value of N, represents size of Arr**



**3 -> Value of Arr\[0]**



**4 -> Value of Arr\[1]**



**5 -> Value of Arr\[2]**



**8 -> Value of Arr\[3]**



**9 -> Value of Arr\[4]**



**Output :**



**5**



&#x20;   **Explanation:**

&#x20;   **For example,**



&#x20;   **Arr\[]={7,4,8,2,9}**



&#x20;   **As 7 is the first element, it will consider in the result.**



&#x20;   **8 and 9 are also the elements that are greater than all of its previous elements.**



&#x20;   **Since total of  3 elements is present in the array that meets the condition.**



&#x20;   **Hence the output = 3.**

**Input Format**



**Array size and array elements**



**Constraints**



**No Constraints**



**Output Format**



**Execute the output in the given format**



**Sample Input 0**



**7**

**5 6 8 2 3 9 1**

**Sample Output 0**



**4**

**Sample Input 1**



**9**

**2 4 5 7 2 9 8 5 4**

**Sample Output 1**



**5**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

count = 1

maximum = a\[0]

for i in range(1, n):

&#x20;   if a\[i] > maximum:

&#x20;       count = count + 1

&#x20;       maximum = a\[i]

print(count)



20\.**The function accepts two positive integers ‘r’ and ‘unit’ and a positive integer array ‘arr’ of size ‘n’ as its argument ‘r’ represents the number of rats present in an area, ‘unit’ is the amount of food each rat consumes and each ith element of array ‘arr’ represents the amount of food present in ‘i+1’ house number, where 0 <= i**



**Note:**



**Return -1 if the array is null Return 0 if the total amount of food from all houses is not sufficient for all the rats. Computed values lie within the integer range.**



**Explanation: Total amount of food required for all rats = r \* unit**



**= 7 \* 2 = 14.**



**The amount of food in 1st houses = 2+8+3+5 = 18. Since, amount of food in 1st 4 houses is sufficient for all the rats. Thus, output is 4.**



**Input Format**



**Input:**



**r: 7**

**unit: 2**

**n: 8**

**arr: 2 8 3 5 7 4 1 2**

**Constraints**



**No Constrains**



**Output Format**



**Output:**



**4**



**Sample Input 0**



**7**

**4**

**10**

**6 4 3 2 1 5 7 4 3 8**

**Sample Output 0**



**Amount of food in 1st 7 houses is sufficient for all the rats**

**Sample Input 1**



**4**

**2**

**5**

**1 1 0 1 1**

**Sample Output 1**



**0**



PROGRAM:

r=int(input())

unit=int(input())

n=int(input())

a = list(map(int, input().split()))

total = r \* unit

sum = 0

count = 0

for i in range(n):

&#x20;   sum = sum + a\[i]

&#x20;   count = count + 1



&#x20;   if sum >= total:

&#x20;       break

if sum < total:

&#x20;   print(0)

else:

&#x20;   print("Amount of food in 1st", count, "houses is sufficient for all the rats")



