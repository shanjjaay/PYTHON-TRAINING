1\.**Write a program to execute the Pattern**



**Input Format**



**Input consist of single integer.**



**Constraints**



**No Constraints**



**Output Format**



**Execute the pattern**



**Sample Input 0**



**3**

**Sample Output 0**



&#x20; **1**

&#x20;**1A1**

**1ABC1**

**Sample Input 1**



**5**

**Sample Output 1**



&#x20;   **1**

&#x20;  **1A1**

&#x20; **1ABC1**

&#x20;**1ABCDE1**

**1ABCDEFG1**



PROGRAM:

n = int(input())

for i in range(n):

&#x20;   for s in range(n - i - 1):

&#x20;       print(" ", end="") 

&#x20;   if i == 0:

&#x20;       print("1")

&#x20;   else:

&#x20;       print("1", end="")

&#x20;       for j in range(2 \* i - 1):

&#x20;           print(chr(65 + j), end="")

&#x20;       print("1")



2\.**Write a program to execute the Pattern.**



**Input Format**



**Input consists single Integer.**



**Constraints**



**Constraints**



**Output Format**



**Execute the pattern**



**Sample Input 0**



**4**

**Sample Output 0**



**\* \* \* \***

**\* 1 2 \***

**\* 3 4 \***

**\* \* \* \***



PROGRAM:

n = int(input())

num = 1

for i in range(n):

&#x20;   for j in range(n):

&#x20;       if j == 0:

&#x20;           print("\*", end=" ")

&#x20;       elif i == 0 or i == n - 1 or j == n - 1:

&#x20;           print("\*", end=" ")

&#x20;       else:

&#x20;           print(num, end=" ")

&#x20;           num = num + 1

&#x20;   print()



3\.**Write a program to execute the Pattern.**



**Input Format**



**Input consists single Integer.**



**Constraints**



**Constraints**



**Output Format**



**Execute the pattern**



**Sample Input 0**



**3**

**Sample Output 0**



**\*\*\*\*\***

&#x20;**\*\*\***

&#x20; **\***

&#x20;**\*\*\***

**\*\*\*\*\***

**Sample Input 1**



**5**

**Sample Output 1**



**\*\*\*\*\*\*\*\*\*** 

&#x20;**\*\*\*\*\*\*\***

&#x20; **\*\*\*\*\***

&#x20;  **\*\*\***

&#x20;   **\***

&#x20;  **\*\*\***

&#x20; **\*\*\*\*\***

&#x20;**\*\*\*\*\*\*\***

**\*\*\*\*\*\*\*\*\***

**Sample Input 2**



**7**

**Sample Output 2**



**\*\*\*\*\*\*\*\*\*\*\*\*\***

&#x20;**\*\*\*\*\*\*\*\*\*\*\***

&#x20; **\*\*\*\*\*\*\*\*\***

&#x20;  **\*\*\*\*\*\*\***

&#x20;   **\*\*\*\*\***

&#x20;    **\*\*\***

&#x20;     **\***

&#x20;    **\*\*\***

&#x20;   **\*\*\*\*\***

&#x20;  **\*\*\*\*\*\*\***

&#x20; **\*\*\*\*\*\*\*\*\***

&#x20;**\*\*\*\*\*\*\*\*\*\*\***

**\*\*\*\*\*\*\*\*\*\*\*\*\***



PROGRAM:

n = int(input())

for i in range(n):

&#x20;   for s in range(i):

&#x20;       print(" ", end="")

&#x20;   for j in range(2 \* (n - i) - 1):

&#x20;       print("\*", end="")

&#x20;   print()

for i in range(n - 2, -1, -1):

&#x20;   for s in range(i):

&#x20;       print(" ", end="")

&#x20;   for j in range(2 \* (n - i) - 1):

&#x20;       print("\*", end="")

&#x20;   print()



4\.**Write a program to execute the Pattern.**



**Input Format**



**Input consists single Integer.**



**Constraints**



**No Constraints**



**Output Format**



**Execute the Pattern.**



**Sample Input 0**



**3**

**Sample Output 0**



&#x20; **\***

&#x20;**\* \***

**\*   \***

&#x20;**\* \***

&#x20; **\***

**Sample Input 1**



**5**

**Sample Output 1**



&#x20;   **\***

&#x20;  **\* \***

&#x20; **\*   \***

&#x20;**\*     \***

**\*       \***

&#x20;**\*     \***

&#x20; **\*   \***

&#x20;  **\* \***

&#x20;   **\***

**Sample Input 2**



**8**

**Sample Output 2**



&#x20;      **\***

&#x20;     **\* \***

&#x20;    **\*   \***

&#x20;   **\*     \***

&#x20;  **\*       \***

&#x20; **\*         \***

&#x20;**\*           \***

**\*             \***

&#x20;**\*           \***

&#x20; **\*         \***

&#x20;  **\*       \***

&#x20;   **\*     \***

&#x20;    **\*   \***

&#x20;     **\* \***

&#x20;      **\***



PROGRAM:

n = int(input())

for i in range(n):

&#x20;   spaces = " " \* (n - 1 - i)

&#x20;   if i == 0:

&#x20;       print(spaces + "\*")

&#x20;   else:

&#x20;       inner = " " \* (2 \* i - 1)

&#x20;       print(spaces + "\*" + inner + "\*")

for i in range(1, n):

&#x20;   row = n - 1 - i

&#x20;   spaces = " " \* i

&#x20;   if row == 0:

&#x20;       print(spaces + "\*")

&#x20;   else:

&#x20;       inner = " " \* (2 \* row - 1)

&#x20;       print(spaces + "\*" + inner + "\*")



5\.**n = int(input())**

**for i in range(n):**

&#x20;   **spaces = " " \* (n - 1 - i)**

&#x20;   **if i == 0:**

&#x20;       **print(spaces + "\*")**

&#x20;   **else:**

&#x20;       **inner = " " \* (2 \* i - 1)**

&#x20;       **print(spaces + "\*" + inner + "\*")**

**for i in range(1, n):**

&#x20;   **row = n - 1 - i**

&#x20;   **spaces = " " \* i**

&#x20;   **if row == 0:**

&#x20;       **print(spaces + "\*")**

&#x20;   **else:**

&#x20;       **inner = " " \* (2 \* row - 1)**

&#x20;       **print(spaces + "\*" + inner + "\*")**



PROGRAM:

n = int(input())

mid = n // 2

for i in range(mid):

&#x20;   lead = " " \* i

&#x20;   inner = " " \* (2 \* (mid - i) - 1)

&#x20;   print(lead + "\*" + inner + "\*")

print(" " \* mid + "\*")

for i in range(mid):

&#x20;   lead = " " \* (mid - 1 - i)

&#x20;   inner = " " \* (2 \* i + 1)

&#x20;   print(lead + "\*" + inner + "\*")



6\.**Write the program to execute the pattern.**



**Input Format**



**Input consists of Single integer.**



**Constraints**



**No Constraints**



**Output Format**



**Execute the Pattern.**



**Sample Input 0**



**7**

**Sample Output 0**



**\*\*\*\*\*\*\*\*\*\*\*\*\***

&#x20;**\*AAAAAAAAA\***

&#x20; **\*BBBBBBB\***

&#x20;  **\*CCCCC\***

&#x20;   **\*DDD\***

&#x20;    **\*E\***

&#x20;     **\***

**Sample Input 1**



**8**

**Sample Output 1**



**\*\*\*\*\*\*\*\*\*\*\*\*\*\*\***

&#x20;**\*AAAAAAAAAAA\***

&#x20; **\*BBBBBBBBB\***

&#x20;  **\*CCCCCCC\***

&#x20;   **\*DDDDD\***

&#x20;    **\*EEE\***

&#x20;     **\*F\***

&#x20;      **\***



PROGRAM:

n = int(input())

for i in range(n):

&#x20;   spaces = " " \* i

&#x20;   if i == 0:

&#x20;       print("\*" \* (2 \* n - 1))

&#x20;   elif i == n - 1:

&#x20;       print(spaces + "\*")

&#x20;   else:

&#x20;       letter = chr(64 + i)

&#x20;       count = 2 \* (n - i) - 3

&#x20;       print(spaces + "\*" + letter \* count + "\*")



7\.**Write the program to execute the pattern program.**



**Input Format**



**Input consist of single integer**



**Constraints**



**No Constraints**



**Output Format**



**Execute the Pattern.**



**Sample Input 0**



**3**

**Sample Output 0**



&#x20; **\***

&#x20;**\*\***

**\*\*\***

&#x20;**\*\***

&#x20; **\***

**Sample Input 1**



**7**

**Sample Output 1**



&#x20;     **\***

&#x20;    **\*\***

&#x20;   **\*\*\***

&#x20;  **\*\*\*\***

&#x20; **\*\*\*\*\***

&#x20;**\*\*\*\*\*\***

**\*\*\*\*\*\*\***

&#x20;**\*\*\*\*\*\***

&#x20; **\*\*\*\*\***

&#x20;  **\*\*\*\***

&#x20;   **\*\*\***

&#x20;    **\*\***

&#x20;     **\***



PROGRAM:

n = int(input())

for i in range(1, n + 1):

&#x20;   spaces = " " \* (n - i)

&#x20;   stars = "\*" \* i

&#x20;   print(spaces + stars)

for i in range(1, n):

&#x20;   spaces = " " \* i

&#x20;   stars = "\*" \* (n - i)

&#x20;   print(spaces + stars)



8\.**Write the Program to execute the program.**



**Input Format**



**Input consist of single integer.**



**Constraints**



**No Constraints**



**Output Format**



**Execute the pattern**



**Sample Input 0**



**7**

**Sample Output 0**



**+     +**

**+     +**

**+     +**

**+$$$$$+**

**+     +**

**+     +**

**+     +**

**Sample Input 1**



**11**

**Sample Output 1**



**+         +**

**+         +**

**+         +**

**+         +**

**+         +**

**+$$$$$$$$$+**

**+         +**

**+         +**

**+         +**

**+         +**

**+         +**



PROGRAM:

n = int(input())

mid = n // 2



for i in range(n):

&#x20;   if i == mid:

&#x20;       print("+" + "$" \* (n - 2) + "+")

&#x20;   else:

&#x20;       print("+" + " " \* (n - 2) + "+")



9\.**Write a program to execute the pattern.**



**Input Format**



**Input consists of one Integer.**

**Constraints**



**No Contraints**



**Output Format**



**Display the pattern.**

**Sample Input 0**



**3**

**Sample Output 0**



**01    02    03**

**04    05    06**

**07    08    09**

**Sample Input 1**



**4**

**Sample Output 1**



**01    02    03    04**

**05    06    07    08**

**09    10    11    12**

**13    14    15    16**



PROGRAM:

n = int(input())

num = 1

for i in range(n):

&#x20;   row = \[]

&#x20;   for j in range(n):

&#x20;       row.append(f"{num:02d}")

&#x20;       num += 1

&#x20;   print(" ".join(row))



10\.**Write a program to execute the pattern.**



**Input Format**



**Input consists of one Integer.**

**Constraints**



**No Contraints**



**Output Format**



**Display the pattern.**

**Sample Input 0**



**3**

**Sample Output 0**



**01**

**02    03**

**04    05    06**

**Sample Input 1**



**7**

**Sample Output 1**



**01**

**02    03**

**04    05    06**

**07    08    09    10**

**11    12    13    14    15**

**16    17    18    19    20    21**

**22    23    24    25    26    27    28**

**Sample Input 2**



**9**

**Sample Output 2**



**01**

**02    03**

**04    05    06**

**07    08    09    10**

**11    12    13    14    15**

**16    17    18    19    20    21**

**22    23    24    25    26    27    28**

**29    30    31    32    33    34    35    36**

**37    38    39    40    41    42    43    44    45**



PROGRAM:

n = int(input())

num = 1

for i in range(1, n + 1):

&#x20;   for j in range(i):

&#x20;       if num < 10:

&#x20;           print("0" + str(num), end="")

&#x20;       else:

&#x20;           print(num, end="")

&#x20;       if j < i - 1:

&#x20;           print("\\t", end="")

&#x20;           

&#x20;       num = num + 1

&#x20;   print()



11\.**Write a program to execute the pattern.**



**Input Format**



**Input consists of one Integer.**

**Constraints**



**No Contraints**



**Output Format**



**Display the pattern.**

**Sample Input 0**



**1**

**Sample Output 0**



**A**

**Sample Input 1**



**3**

**Sample Output 1**



**A**

**B    C**

**D    E    F**



PROGRAM:

n = int(input())

ch = 65

for i in range(1, n + 1):

&#x20;   for j in range(i):

&#x20;       print(chr(ch), end="")

&#x20;       if j < i - 1:

&#x20;           print("\\t", end="")

&#x20;       ch += 1

&#x20;   print()

