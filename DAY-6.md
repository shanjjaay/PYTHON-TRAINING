1\.**You are given a 0-indexed string s that has lowercase English letters in its even indices and digits in its odd indices.**



**You must perform an operation shift(c, x), where c is a character and x is a digit, that returns the xth character after c.**



**For example, shift('a', 5) = 'f' and shift('x', 0) = 'x'. For every odd index i, you want to replace the digit s\[i] with the result of the shift(s\[i-1], s\[i]) operation.**



**Return s after replacing all digits. It is guaranteed that shift(s\[i-1], s\[i]) will never exceed 'z'.**



**Note that shift(c, x) is not a preloaded function, but an operation to be implemented as part of the solution.**



**Input Format**



**Example 1:**



**Input: s = "a1c1e1"**



**Output: "abcdef"**



**Explanation: The digits are replaced as follows:**



**s\[1] -> shift('a',1) = 'b'**

**s\[3] -> shift('c',1) = 'd'**

**s\[5] -> shift('e',1) = 'f' Example 2:**

**Input: s = "a1b2c3d4e"**



**Output: "abbdcfdhe"**



**Explanation: The digits are replaced as follows:**



**s\[1] -> shift('a',1) = 'b'**

**s\[3] -> shift('b',2) = 'd'**

**s\[5] -> shift('c',3) = 'f'**

**s\[7] -> shift('d',4) = 'h'**

**Constraints**



**Constraints:**



**1 <= s.length <= 100 s consists only of lowercase English letters and digits. shift(s\[i-1], s\[i]) <= 'z' for all odd indices i.**



**Output Format**



**Execute the output in given sample input format**



**Sample Input 0**



**a1c1e1**

**Sample Output 0**



**abcdef**

**Sample Input 1**



**a1b2c3d4e**

**Sample Output 1**



**abbdcfdhe**



PROGRAM:

You are given a 0-indexed string s that has lowercase English letters in its even indices and digits in its odd indices.



You must perform an operation shift(c, x), where c is a character and x is a digit, that returns the xth character after c.



For example, shift('a', 5) = 'f' and shift('x', 0) = 'x'. For every odd index i, you want to replace the digit s\[i] with the result of the shift(s\[i-1], s\[i]) operation.



Return s after replacing all digits. It is guaranteed that shift(s\[i-1], s\[i]) will never exceed 'z'.



Note that shift(c, x) is not a preloaded function, but an operation to be implemented as part of the solution.



Input Format



Example 1:



Input: s = "a1c1e1"



Output: "abcdef"



Explanation: The digits are replaced as follows:



s\[1] -> shift('a',1) = 'b'

s\[3] -> shift('c',1) = 'd'

s\[5] -> shift('e',1) = 'f' Example 2:

Input: s = "a1b2c3d4e"



Output: "abbdcfdhe"



Explanation: The digits are replaced as follows:



s\[1] -> shift('a',1) = 'b'

s\[3] -> shift('b',2) = 'd'

s\[5] -> shift('c',3) = 'f'

s\[7] -> shift('d',4) = 'h'

Constraints



Constraints:



1 <= s.length <= 100 s consists only of lowercase English letters and digits. shift(s\[i-1], s\[i]) <= 'z' for all odd indices i.



Output Format



Execute the output in given sample input format



Sample Input 0



a1c1e1

Sample Output 0



abcdef

Sample Input 1



a1b2c3d4e

Sample Output 1



abbdcfdhe



2\.**You are given a string s. The score of a string is defined as the sum of the absolute difference between the ASCII values of adjacent characters.**



**Return the score of s.**



**Input Format**



**Example 1:**



**Input: s = "hello"**



**Output: 13**



**Explanation:**



**The ASCII values of the characters in s are: 'h' = 104, 'e' = 101, 'l' = 108, 'o' = 111. So, the score of s would be |104 - 101| + |101 - 108| + |108 - 108| + |108 - 111| = 3 + 7 + 0 + 3 = 13.**



**Example 2:**



**Input: s = "zaz"**



**Output: 50**



**Explanation:**



**The ASCII values of the characters in s are: 'z' = 122, 'a' = 97. So, the score of s would be |122 - 97| + |97 - 122| = 25 + 25 = 50.**



**Constraints**



**2 <= s.length <= 100 s consists only of lowercase English letters.**



**Output Format**



**Execute the output in given input format.**



**Sample Input 0**



**zaz**

**Sample Output 0**



**50**

**Sample Input 1**



**hello**

**Sample Output 1**



**13**



PROGRAM:

x = input()

score = 0

for i in range(len(x)-1):

&#x20;   diff = ord(x\[i]) - ord(x\[i+1])

&#x20;   if diff < 0:

&#x20;       diff = -diff

&#x20;   score = score + diff

print(score)



3\.**The function accepts string str of size n as an argument. Could you implement the function that returns 1 if the given string str is a valid password else 0? str is a valid password if it satisfies the conditions below.**



**– At least 4 characters – At least one numeric digit – At Least one Capital Letter – Must not have space or slash (/) – Starting character must not be a number Assumption: Input string will not be empty.**



**Input Format**



**Input 1: aA1\_67**



**Input 2: a987 abC012**



**Constraints**



**No Constraints**



**Output Format**



**Output 1: Your Password is Valid**



**Output 1: Your Password is Valid**



**Sample Input 0**



**abX\_098**

**Sample Output 0**



**Your Password is Valid**

**Sample Input 1**



**Ax9**

**Sample Output 1**



**Your Password is Invalid**



PROGRAM:

s = input()

digit = 0

capital = 0

for i in s:

&#x20;   if i >= '0' and i <= '9':

&#x20;       digit = 1

&#x20;   if i >= 'A' and i <= 'Z':

&#x20;       capital = 1

if len(s) >= 4 and digit == 1 and capital == 1 and s\[0] >= 'A' and s\[0] <= 'z' and not (s\[0] >= '0' and s\[0] <= '9') and ' ' not in s and '/' not in s:

&#x20;   print("Your Password is Valid")

else:

&#x20;   print("Your Password is Invalid")



4\.**s = input()**

**digit = 0**

**capital = 0**

**for i in s:**

&#x20;   **if i >= '0' and i <= '9':**

&#x20;       **digit = 1**

&#x20;   **if i >= 'A' and i <= 'Z':**

&#x20;       **capital = 1**

**if len(s) >= 4 and digit == 1 and capital == 1 and s\[0] >= 'A' and s\[0] <= 'z' and not (s\[0] >= '0' and s\[0] <= '9') and ' ' not in s and '/' not in s:**

&#x20;   **print("Your Password is Valid")**

**else:**

&#x20;   **print("Your Password is Invalid")**



PROGRAM:

x = input()

c = input()

if c == 'Y':

&#x20;   children = input().split(',')

&#x20;   count = len(children) + 1

&#x20;   print("TOTAL MEMBERS:" + str(count))

&#x20;   print("COMISSION DETAILS")

&#x20;   print(x + ": " + str(len(children) \* 500) + " INR")

&#x20;   for name in children:

&#x20;       print(name.strip() + ": 250 INR")

else:

&#x20;   print("Total Members: 1")

&#x20;   print("Comission Details")

&#x20;   print(x + ": 250 INR")



5\.**Write a program to delete the vowels in the given string and display the string without vowels.**



**Input Format**



**Input consists of String1 and string2.**



**Constraints**



**No Constrainst**



**Output Format**



**Output Consists of Statements.**



**Sample Input 0**



**face**

**Sample Output 0**



**fc**



PROGRAM:

x=input()

r=""

for i in x:

&#x20;   if(i != 'a' and i != 'e' and i != 'i' and i != 'o' and i != 'u' and i != 'A' and i != 'E' and i != 'I' and i != 'O' and i != 'U'):

&#x20;       r = r + i

print(r)



6\.**Given a string S(input consisting) of '' and '#'. The length of the string is variable. The task is to find the minimum number of '' or '#' to make it a valid string. The string is considered valid if the number of '' and '#' are equal. The '' and '#' can be at any position in the string.**



**Note : The output will be a positive or negative integer based on number of '\*' and '#' in the input string.**



**(\*>#): positive integer**

**(#>\*): negative integer**

**(#=\*): 0**

**Example 1:**



**Input 1:**



**###\*\*\*   -> Value of S**



**Output :**



**0   → number of \* and # are equal**

**Input Format**



**Input consist of one string**



**Constraints**



**No Constraints**



**Output Format**



**Execute the given output format.check the output data whether it is odd or even.**



**Sample Input 0**



**#\*\*#\*\***

**Sample Output 0**



**The Difference of the character in the given string: 02**

**Sample Input 1**



**\*\*##\*\*#**

**Sample Output 1**



**The Difference of the character in the given string: 001**



PROGRAM:

s=input()

c1=0

c2=0

for i in s:

&#x20;   if i=="\*":

&#x20;       c1+=1

&#x20;   else:

&#x20;       c2+=1

sum=c1-c2

if sum%2==0:

&#x20;   print(f"The Difference of the character in the given string: {sum:02d}")

else:

&#x20;   print(f"The Difference of the character in the given string: {sum:03d}")



7\.**The function accepts a string ‘ str’ of length n and two characters ‘ch1’ and ‘ch2’ as its arguments . Implement the function to modify and return the string ‘ str’ in such a way that all occurrences of ‘ch1’ in original string are replaced by ‘ch2’ and all occurrences of ‘ch2’ in original string are replaced by ‘ch1’.**



**Assumption: String Contains only lower-case alphabetical letters.**



**Note:**



**Return null if string is null. If both characters are not present in string or both of them are same , then return the string unchanged.**



**Example:**



**Input:**

**Str: apples**

**ch1:a**

**ch2:p**

**Output:**

**paales**

**Explanation:**



**The ‘A’ in the original string is replaced with ‘p’, and the ‘p’ in the original string is replaced with ‘a’; thus, the output pales.**

**Input Format**



**Given in the problem statement**



**Constraints**



**No Constraints**



**Output Format**



**Given in the problem statement**



**Sample Input 0**



**hello**

**l**

**e**

**Sample Output 0**



**hleeo**

**Sample Input 1**



**innatetalent**

**e**

**n**

**Sample Output 1**



**ieeatntalnet**



PROGRAM:

s=input()

c1=input()

c2=input()

r=""

for ch in s:

&#x20;   if ch == c1:

&#x20;       r += c2

&#x20;   elif ch == c2:

&#x20;       r += c1

&#x20;   else:

&#x20;       r += ch

print(r)



8\.**A multinational company has developed an online employee portal where every employee must create a unique username before accessing the system. During registration, the HR department noticed that many employees accidentally entered usernames containing spaces, causing login failures and database inconsistencies. To improve the registration process, the company wants to validate usernames before they are stored. A valid username should not contain any blank spaces between characters. If one or more spaces are found, the username must be rejected. Develop a program to determine whether a given username is valid or invalid based on this condition.**



**Problem Statement**



**Given a string representing an employee's username, determine whether it contains any space characters.**



**If the username contains no spaces, print "Valid Username".**

**Otherwise, print "Invalid Username".**

**Input Format**



**A single string S representing the username.**



**Constraints**



**1 ≤ Length of S ≤ 100**

**Username may contain uppercase letters, lowercase letters, digits, underscores, and spaces.**

**Output Format**



**Print:**



**Valid Username if the string contains no spaces.**

**Invalid Username otherwise.**

**Sample Input 0**



**John\_Doe123**

**Sample Output 0**



**Valid Username**

**Sample Input 1**



**JohnDoe**

**Sample Output 1**



**Valid Username**



PROGRAM:

x = input()

if " " in x:

&#x20;   print("Invalid Username")

else:

&#x20;   print("Valid Username")



9\.**A language learning application helps students improve their pronunciation and vocabulary by analyzing the words they enter. One of its features is to identify how many vowels are present in each word or sentence, as vowels play a significant role in pronunciation. The application accepts words from users of different age groups and displays the total vowel count instantly. This feature also helps learners understand vowel patterns in English words. To ensure the analysis is accurate, the application considers both uppercase and lowercase vowels. Develop a program that counts the total number of vowels present in the given string.**



**Problem Statement**



**Given a string S, count the total number of vowels present in it.**



&#x20;       **The vowels are:**



&#x20;       **A, E, I, O, U, a, e, i, o, u**



**Print the total count of vowels.**

**Input Format**



**A single string S.**



**Constraints**



**1 ≤ Length of S ≤ 1000**

**The string may contain uppercase letters, lowercase letters, digits, spaces, and special characters.**

**Only English vowels (a, e, i, o, u) are counted.**

**Output Format**



**Print a single integer representing the number of vowels present in the string.**



**Sample Input 0**



**AEIOU**

**Sample Output 0**



**5**

**Sample Input 1**



**bcdfgh**

**Sample Output 1**



**0**

**Sample Input 2**



**Hello World**

**Sample Output 2**



**3**



PROGRAM:

s = input()

count = 0

for i in s:

&#x20;   if i in "AEIOUaeiou":

&#x20;       count = count + 1

print(count)



10\.**A mobile puzzle game challenges players to enter words that read the same from both directions. Whenever a player submits a word, the game automatically checks whether it is a palindrome. If the word remains unchanged when read from left to right and right to left, the player earns bonus points and advances to the next level. Otherwise, the player is prompted to try another word. To make the game fair, the validation is case-sensitive and considers every character in the input. Develop a program to determine whether the given string is a palindrome.**



**Problem Statement**



**Given a string S, determine whether it is a palindrome.**



**A string is called a palindrome if it reads the same forward and backward.**

**Print "Palindrome" if the string is a palindrome.**

**Otherwise, print "Not Palindrome".**

**Input Format**



**A single string S.**



**Constraints**



**1 ≤ Length of S ≤ 1000**

**The string contains only English alphabets.**

**Comparison is case-sensitive.**

**Output Format**



**Print:**



**Palindrome if the string is a palindrome.**

**Not Palindrome otherwise.**

**Sample Input 0**



**madam**

**Sample Output 0**



**Palindrome**

**Sample Input 1**



**world**

**Sample Output 1**



**Not Palindrome**

**Sample Input 2**



**Madam**

**Sample Output 2**



**Not Palindrome**



PROGRAM:

s = input()

rev = ""

for i in s:

&#x20;   rev = i + rev

if s == rev:

&#x20;   print("Palindrome")

else:

&#x20;   print("Not Palindrome")



11\.**A document editing software provides various text analysis features to improve the quality of written content. One of its features is to count the number of uppercase letters used in a document. This helps users identify whether they have overused capital letters in headings, titles, or paragraphs. The editor scans every character entered by the user and counts only the uppercase English alphabets. Digits, spaces, punctuation marks, and lowercase letters are ignored. Develop a program that counts the total number of uppercase letters present in the given string.**



**Problem Statement**



**Given a string S, count the number of uppercase English letters (A–Z) present in it.**



**Print the total count of uppercase characters.**

**Input Format**



**A single string S.**



**Constraints**



**1 ≤ Length of S ≤ 1000**

**The string may contain uppercase letters, lowercase letters, digits, spaces, and special characters.**

**Only uppercase English alphabets (A–Z) should be counted.**

**Output Format**



**Print a single integer representing the number of uppercase letters in the string.**



**Sample Input 0**



**HeLLo**

**Sample Output 0**



**3**

**Sample Input 1**



**java**

**Sample Output 1**



**0**

**Sample Input 2**



**ChatGPT AI**

**Sample Output 2**



**6**



PROGRAM:

x=input()

count=0

for i in x:

&#x20;   if i >= 'A' and i <= 'Z':

&#x20;       count = count + 1

print(count)



12\.**Write a program to check whether the given strings are anagrams or not.**



**Input Format**



**Input consists of 2 string.**



**Constraints**



**No constraints**



**Output Format**



**Output should print "Strings are anagrams" or "Strings aren't anagrams".**



**Sample Input 0**



**recitals**

**articles**

**Sample Output 0**



**Strings are anagrams**

**Sample Input 1**



**book**

**cook**

**Sample Output 1**



**Strings aren't anagrams**



PROGRAM:

s1=input()

s2=input()

if sorted(s1)==sorted(s2):

&#x20;   print("Strings are anagrams")

else:

&#x20;   print("Strings aren't anagrams")



13\.**A furnishing company is manufacturing a new collection of curtains. The curtains are of two colors aqua(a) and black (b). The curtains color is represented as a string(str) consisting of a’s and b’s of length N. Then, they are packed (substring) into L number of curtains in each box. The box with the maximum number of ‘aqua’ (a) color curtains is labeled. The task here is to find the number of ‘aqua’ color curtains in the labeled box.**



**Note :**



&#x20;      **If ‘L’ is not a multiple of N, the remaining number of curtains should be considered as a substring too. In simple words, after dividing the curtain in sets of ‘L’, any curtains left will be another set(refer example 1)**

**Input Format**



**The input format for testing**



**The candidate has to write the code to accept two inputs separated by a new line.**



**First input- Accept string that contains character a and b only**



**Second input- Accept value for N(Positive integer number)**



**Example 1:**



**Input :**



**bbbaaababa -> Value of str**



**3 -> Value of L**



**Output:**



**3 -> Maximum number of a’s**



**Explanation:**



**From the input given above.**



**Dividing the string into sets of 3 characters each**



**Set 1: {b,b,b}**



**Set 2: {a,a,a}**



**Set 3: {b,a,b}**



**Set 4: {a} -> leftover characters also as taken as another set**



**Among all the sets, Set 2 has more number of a’s. The number of a’s in set 2 is 3.**



**Hence, the output is 3.**



**Example 2:**



**Input :**



**abbbaabbb -> Value of str**



**5 -> Value of L**



**Output:**



**2 -> Maximum number of a’s**



**Explanation:**



**From the input given above,**



**Dividing the string into sets of 5 characters each.**



**Set 1: {a,b,b,b,b}**



**Set 2: {a,a,b,b,b}**



**Among both the sets, set 2 has more number of a’s. The number of a’s in set 2 is 2.**



**Hence, the output is 2.**



**Constraints**



**1<=L<=10**



**1<=N<=50**



**Output Format**



**The output should be a positive integer number of print the message(if any) given in the problem statement.(Check the output in Example 1, Example 2).**



**Sample Input 0**



**baabaaab**

**4**

**Sample Output 0**



**The Maximum number of a's is 003...**

**Sample Input 1**



**baaaabbbbaaab**

**2**

**Sample Output 1**



**The Maximum number of a's is 02...**



PROGRAM:

s = input()

L = int(input())

maximum = 0

for i in range(0, len(s), L):

&#x20;   count = s\[i:i+L].count('a')

&#x20;   if count > maximum:

&#x20;       maximum = count

if maximum >= 3:

&#x20;   print("The Maximum number of a's is 00" + str(maximum) + "...")

else:

&#x20;   print("The Maximum number of a's is 0" + str(maximum) + "...")



14\.**Write a program to sort the given string.**



**Input Format**



**Input consists of 1 string.**



**Constraints**



**No Constraints**



**Output Format**



**Output print the ascending order of given string.**



**Sample Input 0**



**god**

**Sample Output 0**



**The sorted string is dgo**



PROGRAM:

s = input()

s = sorted(s)

print("The sorted string is", "".join(s))



15\.**Sheela wants to find the common data in the two different lists. Could you please help to find it and implement the program. Both lists are non Duplicate data**



**Note-if the data are not found from the list return the Statement Data Not found.**



**Input Format**



**First Input Corresponds to the array size. Second Input Corresponds to the array elements of arr1. Third Input corresponds to the array elements of arr2.**



**Constraints**



**No Constraints**



**Output Format**



**Find the common datas from the two lists.**



**Sample Input 0**



**4**

**a b e f**

**e d h a**

**Sample Output 0**



**The Common data are a e**

**Sample Input 1**



**4**

**m o d g**

**a b c e**

**Sample Output 1**



**Data Not Found**



PROGRAM:

n = int(input())

arr1 = input().split()

arr2 = input().split()

common = \[]

for i in arr1:

&#x20;   if i in arr2:

&#x20;       common.append(i)

if len(common) > 0:

&#x20;   print("The Common data are", \*common)

else:

&#x20;   print("Data Not Found")

