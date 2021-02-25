1. **Sum of n numbers**
`#include <stdio.h>`
`int main()`
`{`
  `int i, classes[6],sum = 0;`
  `printf("Enter 6 numbers:\n");`
  `for(i = 0; i < 6; ++i)`
  `{`
      `// (classes + i) is equivalent to &classes[i]`
      `scanf("%d",(classes + i));`

      `// *(classes + i) is equivalent to classes[i]`
      `sum += *(classes + i);`
  `}`
  `printf("Sum = %d", sum);`
  `return 0;`
`}`


**IMP LINK for Programs:**  
https://www.programiz.com/c-programming/examples/access-array-pointer

    Find Largest Element of an Array
    Print an Integer (Entered by the User)
    Sort Elements in Lexicographical Order (Dictionary Order)
    Calculate Average Using Arrays
    Add Two Matrix Using Multi-dimensional Arrays
    Multiply to Matrix Using Multi-dimensional Arrays
    Find Largest Number Using Dynamic Memory Allocation
    Calculate Standard Deviation

