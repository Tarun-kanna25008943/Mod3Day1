# EX-01 Program to Convert a Given Decimal Value to Binary Using Function (Without Arguments and Without Return Type)

## AIM:
To write a C program that converts a decimal number to its binary equivalent using a function without arguments and without return type.

## ALGORITHM:
1. Start
2. Declare variables: n, bin = 0, rem, pl = 1.
3. Read the decimal number n.
4. Store org = n.
5. Repeat while n > 0:
    a. rem = n % 2
    b. n = n / 2
    c. bin = bin + (rem * pl)
    d. pl = pl * 10
6. Print: org in decimal = bin in binary.
7. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int n, bin = 0, rem, pl = 1;
    printf("Enter the decimal number: ");
    scanf("%d",&n);
    int org = n;
    
    while(n>0)
    {
        rem = n%2;
        n = n/2;
        bin = bin + (rem*pl);
        pl = pl * 10;
    }
    
    printf("%d in decimal = %d in binary",org,bin);
    return 0;
}
```
## OUTPUT:

<img width="660" height="122" alt="image" src="https://github.com/user-attachments/assets/64e92811-cef2-4cc7-bdfb-de507daf8f3d" />

## RESULT:

The program successfully converts a given decimal number into its binary equivalent using a function without arguments and without return type.
