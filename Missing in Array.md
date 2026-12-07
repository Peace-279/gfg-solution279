## 01. Missing in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/missing-number-in-array1416/1)

### Problem Description

**Task:** Given an array arr[] of size n - 1 containing distinct integers in the range [1, n]. The array represents a permutation of the integers from 1 to n with exactly one element missing.Find and return the missing element.Examples:Input: arr[] = [1, 2, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Only 1 is present so the missing element is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 22:24:34
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    int missingNum(int arr[]) {
        // code here
        long x=arr.length+1;
        long sum=0;
        for(int ele:arr){
            sum=sum+ele;
        }
        long rsum=(x*(x+1))/2;
        long missing = rsum - sum;
        return (int) missing;
    }
}
```

*Generated on: 12/7/2026, 10:25:23 PM*