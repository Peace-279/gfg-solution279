## 01. Reverse Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-an-array/1)

### Problem Description

**Task:** Given an array of integers arr[], reverse the array in place.Examples:Input: arr = [1, 4, 3, 2, 6, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1]Explanation: The array has only single element, hence the reversed array is same as the original.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 21:43:18
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public void reverseArray(int arr[]) {
        // code here
        int x = arr.length;
        int i=0;
        int j=x-1;
        ArrayList<Integer> y=new ArrayList<>();
        while(i<j){
         int temp = arr[i];
         arr[i] = arr[j];
         arr[j] = temp;
         i++;
         j--;
        }
        for(int ele:arr){
            y.add(ele);
        }
    }
}
```

*Generated on: 12/7/2026, 9:44:04 PM*