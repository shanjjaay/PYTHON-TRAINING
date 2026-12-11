1\.**Given an array and a integer k.we need to find the maximum element in each of the contiguous subarrays.**



**Input Format**



**Input: 2 4 7 1 6 3 K=3**



**Constraints**



**No Constraints**



**Output Format**



**Output:7776**



**The subarrays will be \[2,4,7], \[4,7,1],\[7,1,6] and \[1,6,3]. The maximum numbers from the subarrays are**



**7 7 7 6**



**Sample Input 0**



**6**

**2 4 7 1 6 3**

**3**

**Sample Output 0**



**7 7 7 6**

**Sample Input 1**



**6**

**2 4 7 1 6 3**

**2**

**Sample Output 1**



**4 7 7 6 6**



PROGRAM:

a=int(input())

l=list(map(int,input().split()))

k=int(input())

for i in range(a - k + 1):

&#x20;   maximum = max(l\[i:i+k])

&#x20;   print(maximum,end=" ")



2\.**Given a sequence of integers, referred to as ‘nums’, and another integer ‘k’, the task is to find the total count of subarrays where the sum equals ‘k’. A subarray is defined as a continuous, non-empty sequence of elements within the array.**



**Example 1:**



**Input: nums = \[1,1,1], k = 2**



**Output: 2**



**Example 2:**



**Input: nums = \[1,2,3], k = 3**



**Output: 2**



**Input Format**



**Input corresponds to the array elements and the target values.**

**Constraints**



**The length of ‘nums’ is between 1 and 2 \* 10^4 inclusive.**

**Each element in ‘nums’ is between -1000 and 1000 inclusive.**

**‘k’ is between 10^7 and 10^7 inclusive.**

**Output Format**



**Execute the total count of subarray whereas equals to the target values.**



**Sample Input 0**



**4**

**4 3 2 1**

**7**

**Sample Output 0**



**The count of the subarray whereas equals to the target is : 1**



PROGRAM:

n = int(input())

arr = list(map(int, input().split()))

k = int(input())

count = 0

for i in range(n):

&#x20;   total = 0

&#x20;   for j in range(i, n):

&#x20;       total += arr\[j]

&#x20;       if total == k:

&#x20;           count += 1

print("The count of the subarray whereas equals to the target is :", count)



3\.**Write a program to find the type of array as whether it is even, odd or mixed. If all the elements of an array are even, then display the array type as even. If all the elements of an array are odd, then display the array type as odd. If an array has both even and odd elements, then display the array type as mixed.**



**Input Format**



**Input consists of 1 integer and 1 array.**

**Integer corresponds to the size of the array.**

**Constraints**



**No Constraints**



**Output Format**



**print the statement whether the given array type is even, odd or mixed**

**Sample Input 0**



**5**

**9**

**2**

**1**

**3**

**5**

**Sample Output 0**



**Mixed**

**Sample Input 1**



**4**

**2**

**4**

**6**

**8**

**Sample Output 1**



**Even**

**Sample Input 2**



**3**

**1**

**3**

**5**

**Sample Output 2**



**Odd**



PROGRAM:

n = int(input())

a = \[]

for i in range(n):

&#x20;   a.append(int(input()))

even = 0

odd = 0

for i in a:

&#x20;   if i % 2 == 0:

&#x20;       even += 1

&#x20;   else:

&#x20;       odd += 1

if even == n:

&#x20;   print("Even")

elif odd == n:

&#x20;   print("Odd")

else:

&#x20;   print("Mixed")



4\.**Write a program to find the sum of Zig-Zag pattern in a given matrix.**



**Input Format**



**Input consists of 2 integers and 1 2D-array.**

**first input correspond to the size of rows and columns.**

**second input correspond to the array elements.**

**Constraints**



**No Constraints**



**Output Format**



**print the sum of zig zag value.**

**Sample Input 0**



**3**

**3**

**1 2 3**

**4 5 6**

**7 8 9**

**Sample Output 0**



**Sum of Zig-Zag pattern is 35**

**Sample Input 1**



**2**

**2**

**1 1**

**1 2**

**Sample Output 1**



**Sum of Zig-Zag pattern is 5**



PROGRAM:

r = int(input())

c = int(input())

a = \[]

for i in range(r):

&#x20;   row = list(map(int, input().split()))

&#x20;   a.append(row)

s = 0

for j in range(c):

&#x20;   s += a\[0]\[j]

for i in range(1, r - 1):

&#x20;   s += a\[i]\[c // 2]

for j in range(c):

&#x20;   s += a\[r - 1]\[j]

print("Sum of Zig-Zag pattern is", s)



5\.**Write a program to find the sum of boundaries of a given matrix**



**Input Format**



**first input corresponds to the array size of row and column.**

**second input corresponds to the array elements.**

**Constraints**



**No Constraints**



**Output Format**



**print the sum of boundaries value.**

**Sample Input 0**



**3**

**3**

**5 8 2**

**3 6 8**

**1 5 9**

**Sample Output 0**



**Sum of boundary is 41**

**Sample Input 1**



**5**

**5**

**1 3 6 9 3**

**-5 7 2 8 1**

**4 8 0 2 5**

**-11 5 7 2 8**

**2 5 13 25 30**

**Sample Output 1**



**Sum of boundary is 99**



PROGRAM:

r = int(input())

c = int(input())

a = \[]

for i in range(r):

&#x20;   a.append(list(map(int, input().split())))

s = 0

for i in range(r):

&#x20;   for j in range(c):

&#x20;       if i == 0 or i == r-1 or j == 0 or j == c-1:

&#x20;           s += a\[i]\[j]

print("Sum of boundary is", s)



6\.**Write a program to execute the transpose of the given 2D matrix.**



**Input Format**



**first input consists of array size(row and column)**

**second input consists of array elements.**

**Constraints**



**No Constraint**



**Output Format**



**Execute the transpose of the given matrix**



**Sample Input 0**



**3**

**1**

**2**

**3**

**4**

**5**

**6**

**7**

**8**

**9**

**Sample Output 0**



**Array elements are:**

**1 2 3**

**4 5 6**

**7 8 9**

**Transpose matrix is:**

**1 4 7**

**2 5 8**

**3 6 9**



PROGRAM:

n = int(input())

values = \[]

while len(values) < n \* n:

&#x20;   values += list(map(int, input().split()))

arr = \[]

k = 0

for i in range(n):

&#x20;   row = \[]

&#x20;   for j in range(n):

&#x20;       row.append(values\[k])

&#x20;       k += 1

&#x20;   arr.append(row)

print("Array elements are:")

for i in range(n):

&#x20;   for j in range(n):

&#x20;       print(arr\[i]\[j], end=" ")

&#x20;   print()

print("Transpose matrix is:")

for i in range(n):

&#x20;   for j in range(n):

&#x20;       print(arr\[j]\[i], end=" ")

&#x20;   print()



7\.**Given a matrix, and we have to check whether the matrix is a sparse matrix or not.**



**Explanation for sparse matrix:A sparse matrix is a matrix in which most of the elements are zero.**

**Input Format**



**First input consists of row and column size.**

**Secong input consists of array elements.**

**Constraints**



**No Constraints**



**Output Format**



**Execute the statement based the question conditions**



**Sample Input 0**



**3**

**4 5 6**

**7 0 0**

**0 0 0**

**Sample Output 0**



**Matrix is a Sparse Matrix**

**Sample Input 1**



**4**

**1 2 3 4**

**6 7 8 9**

**1 2 3 0**

**6 7 7 4**

**Sample Output 1**



**Matrix is not a Sparse Matrix**



PROGRAM:

r = int(input())

matrix = \[]

for i in range(r):

&#x20;   row = list(map(int, input().split()))

&#x20;   matrix.append(row)

count = 0

total = 0

for i in range(r):

&#x20;   for j in range(len(matrix\[i])):

&#x20;       total += 1

&#x20;       if matrix\[i]\[j] == 0:

&#x20;           count += 1

if count > total // 2:

&#x20;   print("Matrix is a Sparse Matrix")

else:

&#x20;   print("Matrix is not a Sparse Matrix")



8\.**At a fun fair, a street vendor is selling different colours of balloons. He sells N number of different colours of balloons (B\[]). The task is to find the colour (odd) of the balloon which is present odd number of times in the bunch of balloons.**



**Note: If there is more than one colour which is odd in number, then the first colour in the array which is present odd number of times is displayed. The colours of the balloons can all be either upper case or lower case in the array. If all the inputs are even in number, display the message “All are even”. Explanation:**



**Example 1:**



**7  -> Value of N**

**\[r,g,b,b,g,y,y]  -> B\[] Elements B\[0] to B\[N-1], where each input element is sepārated by ṉew line.**

**Output :**



**r -> \[r,g,b,b,g,y,y]  -> “r” colour balloon is present odd number of times in the bunch.**

**Explanation:**



**From the input array above:**



**r: 1 balloon**

**g: 2 balloons**

**b:  2 balloons**

**y : 2 balloons**

**Hence , r is only the balloon which is odd in number.**



**Example 2:**

**Input:**



**10 -> Value of N**

**\[a,b,b,b,c,c,c,a,f,c] -> B\[], elements B\[0] to B\[N-1] where input each element is separated by new line.**

**Output :**



**b-> ‘b’ colour balloon is present odd number of times in the bunch.**

**Explanation:**



**From the input array above:**



**a: 2 balloons**

**b: 3 balloons**

**c: 4 balloons**

**f: 1 balloons**

**Here, both ‘b’ and ‘f’ have odd number of balloons. But ‘b’ colour balloon occurs first. Hence , b is the output.**



**Input Format**



**Input Format for testing The candidate has to write the code to accept: 2 input**



**First input: Accept value for number of N(Positive integer number). Second Input : Accept N number of character values (B\[]), where each value is separated by a new line.**



**Constraints**



**3<=N<=50 B\[i]={{a-z} or {A-Z}}**



**Output Format**



**Output format for testing The output should be a single literal (Check the output in example 1 and example 2)**



**Sample Input 0**



**6**

**y h y f h h**

**Sample Output 0**



**h**



PROGRAM:

n = int(input())

arr = \[]

while len(arr) < n:

&#x20;   arr += input().split()

found = False

for i in range(n):

&#x20;   count = 0

&#x20;   for j in range(n):

&#x20;       if arr\[i].lower() == arr\[j].lower():

&#x20;           count += 1

&#x20;   if count % 2 != 0:

&#x20;       print(arr\[i])

&#x20;       found = True

&#x20;       break

if not found:

&#x20;   print("All are even")



9\.**A parking lot in a mall has RxC number of parking spaces. Each parking space will either be empty(0) or full(1). The status (0/1) of a parking space is represented as the element of the matrix. The task is to find index of the prpeinzta row(R) in the parking lot that has the most of the parking spaces full(1).**



**Note : RxC- Size of the matrix Elements of the matrix M should be only 0 or 1.**



**Constraints: No Constraints**



**Example: Example 1: Input : 3 -> Value of R(row) 3 -> value of C(column) \[0 1 0 1 1 0 1 1 1] Output : 3 -> Row 3 has a maximum number of 1’s**



**Example 2: input : 4 -> Value of R(row) 3 -> Value of C(column) \[0 1 0 1 1 0 1 0 1 1 1 1] Output : 4 -> Row 4 has a maximum number of 1’s**



**Explanation: Input format:-**



**The first input corresponds to the array size of the row and column.**



**The second input corresponds to the array element.**



**Output format:-**



**Find the maximum of 1s presented in the row.**



**Input Format**



**Given in the problem statement**



**Constraints**



**No Constraints**



**Output Format**



**Given in the problem statement**



**Sample Input 0**



**3**

**3**

**0 1 0**

**1 1 1**

**0 1 1**

**Sample Output 0**



**Row 2 has maximum number of 1's**

**Sample Input 1**



**5**

**5**

**1 0 1 1 0**

**0 0 0 0 0**

**1 1 0 0 1**

**1 0 0 0 1**

**1 1 0 1 1**

**Sample Output 1**



**Row 5 has maximum number of 1's**



PROGRAM:

r = int(input())

c = int(input())

a = \[]

for i in range(r):

&#x20;   row = list(map(int, input().split()))

&#x20;   a.append(row)

max\_count = -1

row\_num = 0

for i in range(r):

&#x20;   count = 0

&#x20;   for j in range(c):

&#x20;       if a\[i]\[j] == 1:

&#x20;           count += 1

&#x20;   if count > max\_count:

&#x20;       max\_count = count

&#x20;       row\_num = i + 1

print("Row", row\_num, "has maximum number of 1's")



10\.**Given an array and a integer k.we need to find the maximum element in each of the contiguous subarrays.**



**The subarrays will be \[2,4,7], \[4,7,1],\[7,1,6] and \[1,6,3]. The maximum numbers from the subarrays are**



**7 7 7 6**



**Input Format**



**Input: 2 4 7 1 6 3**



**K=3**



**Constraints**



**No Constraints**



**Output Format**



**Output:7 7 7 6**



**Sample Input 0**



**7 8 4 5 6 2**

**3**

**Sample Output 0**



**8 8 6 6**



PROGRAM:

a = list(map(int, input().split()))

k = int(input())

for i in range(len(a) - k + 1):

&#x20;   m = a\[i]

&#x20;   for j in range(i, i + k):

&#x20;       if a\[j] > m:

&#x20;           m = a\[j]

&#x20;   print(m, end=" ")



11\.**Given a sequence of integers, referred to as ‘nums’, and another integer ‘k’, the task is to find the total count of subarrays where the sum equals ‘k’. A subarray is defined as a continuous, non-empty sequence of elements within the array.**



**Example 1:**



**Input: nums = \[1,1,1], k = 2**



**Output: 2**



**Example 2:**



**Input: nums = \[1,2,3], k = 3**



**Output: 2**



**Constraints:**



**The length of ‘nums’ is between 1 and 2 \* 10^4 inclusive. Each element in ‘nums’ is between -1000 and 1000 inclusive. ‘k’ is between 10^7 and 10^7 inclusive.**



**Input Format**



**Given in the problem statement**



**Constraints**



**No Constraints**



**Output Format**



**Given in the problem statement**



**Sample Input 0**



**5**

**7 8 9 1 2**

**10**

**Sample Output 0**



**1**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

k = int(input())

count = 0

for i in range(n):

&#x20;   s = 0

&#x20;   for j in range(i, n):

&#x20;       s += a\[j]

&#x20;       if s == k:

&#x20;           count += 1

print(count)



12\.**Alice and Bob take turns playing a game, with Alice starting first.**



**Initially, there is a number n on the chalkboard. On each player's turn, that player makes a move consisting of:**



**Choosing any x with 0 < x < n and n % x == 0. Replacing the number n on the chalkboard with n - x. Also, if a player cannot make a move, they lose the game.**



**Return true if and only if Alice wins the game, assuming both players play optimally.**



**Explanation: Alice chooses 1, Bob chooses 1, and Alice has no more moves.**



**Input Format**



**Example: Example 1:**



**Input: n = 2 Output: true Explanation: Alice chooses 1, and Bob has no more moves. Example 2:**



**Input: n = 3 Output: false**



**Constraints**



**No Constraints**



**Output Format**



**Explanation:**



**Alice chooses 1, Bob chooses 1, and Alice has no more moves.**



**Sample Input 0**



**6**

**Sample Output 0**



**true**

**Sample Input 1**



**9**

**Sample Output 1**



**false**



PROGRAM:

n = int(input())

if n % 2 == 0:

&#x20;   print("true")

else:

&#x20;   print("false")



13\.**You are given an array prices where prices\[i] is the price of a given stock on the ith day.**



**You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.**



**Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.**



**Input Format**



**Example 1:**



**Input: prices = \[7,1,5,3,6,4] Output: 5 Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5. Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell. Example 2:**



**Input: prices = \[7,6,4,3,1] Output: 0 Explanation: In this case, no transactions are done and the max profit = 0.**



**Constraints**



**No Constraints**



**Output Format**



**Given the output in the given format**



**Sample Input 0**



**6**

**7 1 5 3 6 4**

**Sample Output 0**



**5**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

min\_price = a\[0]

profit = 0

for i in range(1, n):

&#x20;   if a\[i] < min\_price:

&#x20;       min\_price = a\[i]

&#x20;   else:

&#x20;       if a\[i] - min\_price > profit:

&#x20;           profit = a\[i] - min\_price

print(profit)



14\.**You are given an n x n 2D matrix representing an image, rotate the image by 90 degrees (clockwise).**



**You have to rotate the image in-place, which means you have to modify the input 2D matrix directly. DO NOT allocate another 2D matrix and do the rotation.**



**Input Format**



**Example: Example 1:**



**Input: matrix = \[\[1,2,3],\[4,5,6],\[7,8,9]] Output: \[\[7,4,1],\[8,5,2],\[9,6,3]] Example 2:**



**Input: matrix = \[\[5,1,9,11],\[2,4,8,10],\[13,3,6,7],\[15,14,12,16]] Output: \[\[15,13,2,5],\[14,3,4,1],\[12,6,8,9],\[16,7,10,11]]**



**Constraints**



**No Constraints**



**Output Format**



**Execute the output in the given format**



**Sample Input 0**



**4**

**1 2 3 4**

**5 6 7 8**

**9 1 4 3**

**3 2 1 5**

**Sample Output 0**



**After Rotation**

**3 9 5 1**

**2 1 6 2**

**1 4 7 3**

**5 3 8 4**



PROGRAM:

n = int(input())

a = \[]

for i in range(n):

&#x20;   row = list(map(int, input().split()))

&#x20;   a.append(row)

for i in range(n):

&#x20;   for j in range(i + 1, n):

&#x20;       a\[i]\[j], a\[j]\[i] = a\[j]\[i], a\[i]\[j]

for i in range(n):

&#x20;   a\[i].reverse()

print("After Rotation")

for i in range(n):

&#x20;   for j in range(n):

&#x20;       print(a\[i]\[j], end=" ")

&#x20;   print()



15\.**You are given the ArrayList. The list can be represented as:**



**L0 → L1 → … → Ln - 1 → Ln Reorder the list to be on the following form:**



**L0 → Ln → L1 → Ln - 1 → L2 → Ln - 2 → … Note: Execute the data same in ArrayList or LinkedList**



**Constraints: No Constraints**



**Explanation: No Explanation**



**Input Format**



**Example 1:**



**Input: List = \[1,2,3,4] Output: \[1,4,2,3]**



**Example 2:**



**Input: List = \[1,2,3,4,5] Output: \[1,5,2,4,3]**



**Constraints**



**No Constraints**



**Output Format**



**Execute in the given sample format**



**Sample Input 0**



**5**

**1 2 3 4 5**

**Sample Output 0**



**Reorder List is:**

**\[1, 5, 2, 4, 3]**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

b = \[]

i = 0

j = n - 1

while i <= j:

&#x20;   b.append(a\[i])

&#x20;   if i != j:

&#x20;       b.append(a\[j])

&#x20;   i += 1

&#x20;   j -= 1

print("Reorder List is:")

print(b)



16\.**You are given with an array. For each element present in the array your task is to print the next smallest than that number. If it is not smallest print -1**



**Input Format**



**You are given a number ‘n’ representing size of array. And n space separated numbers.**



**Constraints**



**No Constraints**



**Output Format**



**Print the next smallest number present in array and -1 if no smallest is present**



**Sample Input 0**



**7**

**10 7 9 3 2 1 15**

**Sample Output 0**



**7 3 3 2 1 -1 -1**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

for i in range(n):

&#x20;   found = -1

&#x20;   for j in range(i + 1, n):

&#x20;       if a\[j] < a\[i]:

&#x20;           found = a\[j]

&#x20;           break

&#x20;   print(found, end=" ")



17\.**Rhea Pandey’s teacher has asked her to prepare well for the lesson on seasons. When her teacher tells a month, she needs to say the season corresponding to that month. Write a program to solve the above task.**



**Spring – March to May, Summer – June to August, Autumn – September to November and, Winter – December to February. Month should be in the range 1 to 12. If not the output should be “Invalid month”.**



**Input Format**



**One Integer data**



**Constraints**



**No Constraints**



**Output Format**



**Execute the statement based on the conditions**



**Sample Input 0**



**Enter the month:3**

**Sample Output 0**



**Season:Spring**

**Sample Input 1**



**Enter the month:15**

**Sample Output 1**



**Invalid month**



PROGRAM:

s = input()

month = int(s.split(":")\[-1])

if month >= 1 and month <= 12:

&#x20;   if month >= 3 and month <= 5:

&#x20;       print("Season:Spring")

&#x20;   elif month >= 6 and month <= 8:

&#x20;       print("Season:Summer")

&#x20;   elif month >= 9 and month <= 11:

&#x20;       print("Season:Autumn")

&#x20;   else:

&#x20;       print("Season:Winter")

else:

&#x20;   print("Invalid month")



18\.**A retail company stores the monthly sales revenue of its branch offices in an array. At the end of every quarter, the management recognizes the best-performing branch with a special award. For the next level of appreciation, they also need to identify the branch with the second-highest distinct sales. Since multiple branches may record the same revenue, duplicate values should not be considered separately. The system should efficiently process large datasets and return the second-largest unique sales value. If no second-largest distinct value exists, the system should return -1.**



**Problem Statement**



**Given an integer array representing the sales revenue of different branches, find the second largest distinct element in the array.**



**If a second largest distinct element does not exist, print -1.**

**Input Format**



**The first line contains an integer N, representing the number of elements. The second line contains N space-separated integers.**



**Constraints**



**1 ≤ N ≤ 10^5**

**-10^9 ≤ A\[i] ≤ 10^9**

**Output Format**



**Print the second largest distinct element. If it does not exist, print -1.**



**Sample Input 0**



**6**

**100 25 75 60 80 90**

**Sample Output 0**



**90**

**Sample Input 1**



**5**

**5 5 5 5 5**

**Sample Output 1**



**-1**



PROGRAM:

n = int(input())

arr = list(map(int, input().split()))

arr = sorted(set(arr), reverse=True)

if len(arr) >= 2:

&#x20;   print(arr\[1])

else:

&#x20;   print(-1)



19\.**A university conducts an annual coding competition where the scores of all participants are stored in an array. While the top two performers receive Gold and Silver medals, the organizing committee also needs to identify the third-highest distinct scorer for the Bronze medal. Since multiple students may achieve the same score, duplicate scores should only be counted once. The evaluation system must efficiently process large datasets and accurately determine the third-highest unique score. If fewer than three distinct scores are available, the system should return -1.**



**Problem Statement**

**Given an integer array representing the scores of participants, find the third largest distinct element in the array.**



**If a third largest distinct element does not exist, print -1.**

**Input Format**



**The first line contains an integer N, representing the number of elements. The second line contains N space-separated integers.**



**Constraints**



**1 ≤ N ≤ 10^5**

**10^9 ≤ A\[i] ≤ 10^9**

**Output Format**



**Print the third largest distinct element. If it does not exist, print -1.**



**Sample Input 0**



**7**

**100 90 80 70 60 50 40**

**Sample Output 0**



**80**

**Sample Input 1**



**6**

**5 5 5 5 5 5**

**Sample Output 1**



**-1**

**Sample Input 2**



**8**

**25 40 60 80 80 50 40 70**

**Sample Output 2**



**60**



PROGRAM:

n = int(input())

arr = list(map(int, input().split()))

arr = sorted(set(arr), reverse=True)

if len(arr) >= 3:

&#x20;   print(arr\[2])

else:

&#x20;   print(-1)



20\.**Write a program to find the sum of Zig-Zag pattern in a given matrix.**



**Input Format**



**Input consists of 2 integers and 1 2D-array.**

**first input correspond to the size of rows and columns.**

**second input correspond to the array elements.**

**Constraints**



**No Constraints**



**Output Format**



**print the sum of zig zag value.**

**Sample Input 0**



**3**

**3**

**1 2 3**

**4 5 6**

**7 8 9**

**Sample Output 0**



**Sum of Zig-Zag pattern is 35**

**Sample Input 1**



**2**

**2**

**1 1**

**1 2**

**Sample Output 1**



**Sum of Zig-Zag pattern is 5**



PROGRAM:

r = int(input())

c = int(input())

arr = \[]

for i in range(r):

&#x20;   arr.append(list(map(int, input().split())))

s = 0

for j in range(c):

&#x20;   s += arr\[0]\[j]

for i in range(1, r-1):

&#x20;   s += arr\[i]\[c-1-i]

if r > 1:

&#x20;   for j in range(c):

&#x20;       s += arr\[r-1]\[j]

print("Sum of Zig-Zag pattern is", s)



21\.**A warehouse maintains a list of product IDs in the order they are received for storage. During a quality audit, inspectors review products in fixed-size batches of K items. To simplify the inspection process, the products within each batch must be processed in reverse order while keeping the batches in their original sequence. If the last batch contains fewer than K products, it should also be reversed. Design an efficient program to rearrange the product IDs according to the auditing requirement.**



**Problem Statement**



**Given an array of integers and an integer K, reverse the elements of the array in groups of size K. If the last group contains fewer than K elements, reverse that group as well.**

**Input Format**



**The first line contains an integer N, representing the number of elements in the array. The second line contains N space-separated integers. The third line contains an integer K, representing the group size.**



**Constraints**



**1 ≤ N ≤ 10^5**

**1 ≤ K ≤ N**

**10^9 ≤ A\[i] ≤ 10^9**

**Output Format**



**Print the array after reversing every group of K elements.**



**Sample Input 0**



**6**

**11 22 33 44 55 66**

**1**

**Sample Output 0**



**11 22 33 44 55 66**

**Sample Input 1**



**9**

**100 200 300 400 500 600 700 800 900**

**6**

**Sample Output 1**



**600 500 400 300 200 100 900 800 700**



PROGRAM:

n = int(input())

arr = list(map(int, input().split()))

k = int(input())

for i in range(0, n, k):

&#x20;   arr\[i:i+k] = arr\[i:i+k]\[::-1]

print(\*arr)



22\.**A customer support company maintains the weekly shift schedule of its employees in an array. To ensure fair distribution of responsibilities, the schedule is rotated by K positions at the beginning of every week. Employees who reach the end of the schedule continue from the beginning, maintaining the same relative order. Since the company manages thousands of employees across multiple branches, the rotation must be performed efficiently. Your task is to update the shift schedule after rotating it by K positions to the right.**



**Given an array of integers and an integer K, rotate the array to the right by K positions.**



**Note: If K is greater than the size of the array, consider K = K % N.**

**Input Format**



**The first line contains an integer N, representing the number of elements in the array.**

**The second line contains N space-separated integers.**

**The third line contains an integer K, representing the number of positions to rotate.**

**Constraints**



**1 ≤ N ≤ 10^5**

**0 ≤ K ≤ 10^9**

**-10^9 ≤ A\[i] ≤ 10^9**

**Output Format**



**Print the array after rotating it to the right by K positions.**

**Sample Input 0**



**4**

**100 200 300 400**

**0**

**Sample Output 0**



**100 200 300 400**

**Sample Input 1**



**6**

**10 20 30 40 50 60**

**2**

**Sample Output 1**



**50 60 10 20 30 40**



PROGRAM:

n = int(input())

arr = list(map(int, input().split()))

k = int(input())



k = k % n



arr = arr\[-k:] + arr\[:-k]



print(\*arr)



23\.**Problem: You are given two integer arrays A and B of length N on which you have to perform below operation: In one operation, you can swap any two elements of 'A' or any two elements of 'B'**



**Your task is to find and return an integer value representing the minimum possible sum of A\[i]\*B\[i] after performing the above operation any number of times. Note: The operation can also be performed 0 number of times.**



**Example 1:**



**input1: 4**

**input2: {1,4,1,6}**

**input3: {1,4,3,4}**

**Output: 25**



**Explanation: Here A = {1,4,3,2} and B = {1,4,3,4}. To minimize the sum, we can swap the first two elements of A i.e., 4 and 1. The array will now become (4,1,3,2). The sum obtained will be 25, which is the minimum. Hence, 25 is returned as the output.**

**Example 2:**



**input1: 3**

**input2: (4,1,6)**

**input3: (3,1,2)**

**Output: 17**



**Explanation: Here, A = (4,1,6) and B= (3,1,2). To minimize the sum, we can swap the first two elements of A. i.e., 4 and 1 and the last two elements of B i.e., 1 and 2. The array A and B will now become (1,4,6) and (3,2,1) respectively. The sum obtained will be 17, which is the minimum. Hence, 17 is returned as the output.**

**Input Format**



**Input Specification:**



**input1: An integer value N representing the size of arrays.**

**input2: An integer array A**

**input3: An integer array B**

**Constraints**



**No Constraints**



**Output Format**



**Output Specification: Return an integer value representing the minimum possible sum of A\[i]\*B\[i] after performing the above operation any number of times.**



**Sample Input 0**



**3**

**4 1 6**

**3 1 2**

**Sample Output 0**



**17**

**Sample Input 1**



**5**

**5 4 3 2 1**

**1 2 3 4 5**

**Sample Output 1**



**35**



PROGRAM:

n = int(input())

a = list(map(int, input().split()))

b = list(map(int, input().split()))

a.sort()

b.sort(reverse=True)

s = 0

for i in range(n):

&#x20;   s += a\[i] \* b\[i]

print(s)



24\.**A party has been organised on cruise. The party is organised for a limited time(T). The number of guests entering (E\[i]) and leaving (L\[i]) the party at every hour is represented as elements of the array. The task is to find the maximum number of guests present on the cruise at any given instance within T hours.**



**Example:**



**Input :**



**5 -> Value of T \[7,0,5,1,3] -> E\[], Element of E\[0] to E\[N-1], where input each element is separated by new line \[1,2,1,3,4] -> L\[], Element of L\[0] to L\[N-1], while input each element is separate by new line. Output : 8 -> Maximum number of guests on cruise at an instance.**



**Explanation: Explanation:**



**1st hour: Entry : 7 Exit: 1 No. of guests on ship : 6**



**2nd hour : Entry : 0 Exit : 2 No. of guests on ship : 6-2=4**



**Hour 3: Entry: 5 Exit: 1 No. of guests on ship : 4+5-1=8**



**Hour 4: Entry : 1 Exit : 3 No. of guests on ship : 8+1-3=6**



**Hour 5: Entry : 3 Exit: 4 No. of guests on ship: 6+3-4=5 Hence, the maximum number of guests within 5 hours is 8.**



**Input Format**



**Given in the problem statement**



**Constraints**



**1<=T<=25 0<= E\[i] <=500 0<= L\[i] <=500**



**Output Format**



**Given in the problem statement**



**Sample Input 0**



**5**

**7 0 5 1 3**

**1 2 1 3 4**

**Sample Output 0**



**Maximum number of guests within 5 hours is 8**

**Sample Input 1**



**4**

**2 1 7 5**

**0 3 2 1**

**Sample Output 1**



**Maximum number of guests within 4 hours is 9**



PROGRAM:

t = int(input())

e = list(map(int, input().split()))

l = list(map(int, input().split()))



guests = 0

maximum = 0



for i in range(t):

&#x20;   guests = guests + e\[i] - l\[i]



&#x20;   if guests > maximum:

&#x20;       maximum = guests



print("Maximum number of guests within", t, "hours is", maximum)



25\.**Raj wants to know the maximum marks scored by him in each semester. The mark should be between 0 to 100 ,if goes beyond the range display “You have entered invalid mark.”**



**Sample Input 1:**



**Enter no of semester:3**

**Enter no of subjects in 1 semester:3**

**Enter no of subjects in 2 semester:4**

**Enter no of subjects in 3 semester:2**

**Marks obtained in semester 1: 50 60 70**

**Marks obtained in semester 2: 90 98 76 67**

**Marks obtained in semester 3: 89 76**

**Sample Output 1:**



**Maximum mark in 1 semester:70**

**Maximum mark in 2 semester:98**

**Maximum mark in 3 semester:89**

**Input Format**



**First input get the number of semester.**

**Then get the input for no of subject for each semster.**

**Then get the input for no of marks in the each semester.**

**Constraints**



**No Constraints**



**Output Format**



**Find the maximum mark in the each semesters**



**Sample Input 0**



**2**

**3**

**2**

**45**

**55**

**65**

**88**

**79**

**Sample Output 0**



**Enter no of semester:**

**2**

**Enter no of subjects in 1 semester:**

**3**

**Enter no of subjects in 2 semester:**

**2**

**Marks obtained in semester 1:**

**45**

**55**

**65**

**Marks obtained in semester 2:**

**88**

**79**

**Maximum mark in 1 semester:65**

**Maximum mark in 2 semester:88**

**Sample Input 1**



**1**

**3**

**85**

**120**

**90**

**Sample Output 1**



**Enter no of semester:**

**1**

**Enter no of subjects in 1 semester:**

**3**

**Marks obtained in semester 1:**

**85**

**120**

**90**

**You have entered invalid mark.**



PROGRAM:

print("Enter no of semester:")

n = int(input())

print(n)



subjects = \[0] \* n

for i in range(n):

&#x20;   print("Enter no of subjects in", i + 1, "semester: ")

&#x20;   subjects\[i] = int(input())

&#x20;   print(subjects\[i])



maximum = \[0] \* n

invalid = False



for i in range(n):

&#x20;   print(f"Marks obtained in semester {i + 1}:")

&#x20;   for k in range(subjects\[i]):

&#x20;       m = int(input())

&#x20;       print(m)

&#x20;       if m < 0 or m > 100:

&#x20;           invalid = True

&#x20;       elif m > maximum\[i]:

&#x20;           maximum\[i] = m



if invalid:

&#x20;   print("You have entered invalid mark.")

else:

&#x20;   for i in range(n):

&#x20;       print("Maximum mark in", i + 1, f"semester:{maximum\[i]}")



26\.**You're given strings jewels representing the types of stones that are jewels, and stones representing the stones you have. Each character in stones is a type of stone you have. You want to know how many of the stones you have are also jewels.**



**Letters are case sensitive, so "a" is considered a different type of stone from "A".**



**Input Format**



**Example: Example 1:**



**Input: jewels = "aA", stones = "aAAbbbb" Output: 3 Example 2:**



**Input: jewels = "z", stones = "ZZ" Output: 0**



**Constraints**



**1 <= jewels.length, stones.length <= 50 jewels and stones consist of only English letters. All the characters of jewels are unique.**



**Output Format**



**Execute in the given output format**



**Sample Input 0**



**abc**

**aabccgasdh**

**Sample Output 0**



**6**



PROGRAM:

a=input()

s=input()

c=0

for i in a:

&#x20;   for j in s: 

&#x20;       if (i == j):

&#x20;           c+=1

print(c)



27\.**Problem: In a magical library, each bookshelf is represented by a two-dimensional array A, where each row of the 2D array A\[i] represents the series value of a book.Buy bestselling books online**



**A row is considered magical if the sum of the odd values of the series of a book is even. Your task is to find and return an integer value representing the number of magical rows.**



**Example 1:**



&#x20;   **input1: 3**

&#x20;   **input2: 3**

&#x20;   **input3: ((1, 2, 3), (4, 5, 6), (7, 8, 9))**

&#x20;   **Output: 2**

&#x20;   **Buy bestselling books online**



&#x20;   **Explanation: Here, the given 2D array is {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}**



&#x20;   **In the first row {1, 2, 3} the odd numbers are {1, 3} and their sum is 4 which is even.**

&#x20;   **In the second row {4, 5, 6} the odd numbers are {5} and as there is only one odd element so the sum is 5 which is odd.**

&#x20;   **In the third row {7, 8, 9} the odd numbers are {7, 9} and their sum is 16 which is even.**

&#x20;   **Therefore, there are only 2 magical rows so, 2 is returned as the output.**

**Example 2:**



&#x20;   **input1: 3**

&#x20;   **input2: 2**

&#x20;   **input3: {{2, 4}, {0, 0}, {11, 11}}**

&#x20;   **Output: 1**

&#x20;   **Explanation: Here, the given 2D given array {{2, 4}, {0, 0}, {11, 11}}, Only the last row {11, 11} has odd elements and their sum is 22 which is even. Therefore, there is only 1 magical row so, 1 is returned as the output.**

**Input Format**



**Input Specification:**



**input1: An integer value representing the number of rows in the 2D array.**

**input2: An integer value representing the number of columns in the 2D array.**

**input3: A 2D integer array where each row represents a series of books.**

**Constraints**



**NO Constraints**



**Output Format**



**Output Specification: - Return an integer value representing the number of magical rows.**



**Sample Input 0**



**3**  

**3**    

**1 2 3**  

**4 5 6**  

**7 8 9** 

**Sample Output 0**



**2**

**Sample Input 1**



**2**

**2**

**7 9**  

**2 2**  

**Sample Output 1**



**1**



PROGRAM:

data = open(0).read().split()

r = int(data\[0])

c = int(data\[1])

count = 0

pos = 2

for i in range(r):

&#x20;   total = 0

&#x20;   has\_odd = False

&#x20;   for j in range(c):

&#x20;       x = int(data\[pos])

&#x20;       pos += 1

&#x20;       if x % 2 != 0:

&#x20;           total += x

&#x20;           has\_odd = True

&#x20;   if has\_odd and total % 2 == 0:

&#x20;       count += 1

print(count)



