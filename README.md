# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:
#include <stdio.h>

int main() {
    int num, rem, binary[32];
    int i = 0, k;

    printf("Enter a decimal number: ");
    scanf("%d", &num);

    if (num == 0) {
        printf("Binary equivalent: 0\n");
        return 0;
    }

    while (num > 0) {
        rem = num % 2;
        binary[i] = rem;
        i++;
        num = num / 2;
    }

    printf("Binary equivalent: ");
    for (k = i - 1; k >= 0; k--) {
        printf("%d", binary[k]);
    }
    printf("\n");

    return 0;
}
# Output:
<img width="696" height="160" alt="image" src="https://github.com/user-attachments/assets/6825e9f0-1c99-4ad6-9d05-21fabda9fac3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:#include <stdio.h>
#include <string.h>

int main() {
    char str[200];
    char words[50][50];
    int i = 0, j = 0, k = 0, wordCount = 0;

    printf("Enter a string: ");
    scanf("%[^\n]s", str);

    while (str[i] != '\0') {
        if (str[i] == ' ') {
            if (k > 0) {
                words[j][k] = '\0';
                j++;
                k = 0;
            }
        } else {
            words[j][k] = str[i];
            k++;
        }
        i++;
    }
    if (k > 0) {
        words[j][k] = '\0';
        wordCount = j + 1;
    } else {
        wordCount = j;
    }

    for (i = 0; i < wordCount; i++) {
        if (words[i][0] != '\0') {
            for (j = i + 1; j < wordCount; j++) {
                if (words[j][0] != '\0' && strcmp(words[i], words[j]) == 0) {
                    words[j][0] = '\0';
                }
            }
        }
    }

    printf("String after removing duplicate words: ");
    for (i = 0; i < wordCount; i++) {
        if (words[i][0] != '\0') {
            printf("%s ", words[i]);
        }
    }
    printf("\n");

    return 0;
}
# Output:
<img width="752" height="68" alt="image" src="https://github.com/user-attachments/assets/75b0276b-7af7-468e-8822-b13b8deb1a20" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
