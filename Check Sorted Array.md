## 01. Check Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1)

### Problem Description

**Task:** Given an array arr[], check whether it is sorted in non-decreasing order. Return true if it is sorted otherwise false.Examples:Input: arr[] = [10, 20, 30, 40, 50]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The given array is not sorted.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 20:13:09
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public boolean isSorted(int[] arr) {
        // code here
         
         int x = arr.length;
         for(int i=0 ; i<x-1 ; i++){
            if(arr[i]>arr[i+1]){
                 return false;
            }
        }
              return true;
    }
}
```

*Generated on: 12/6/2026, 8:13:52 PM*