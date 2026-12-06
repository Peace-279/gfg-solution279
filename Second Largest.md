## 01. Second Largest

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/second-largest3735/1)

### Problem Description

**Task:** Given an array of positive integers arr[], return the second largest element from the array. If the second largest element doesn't exist then return -1.Note: The second largest element should not be equal to the largest element.Examples:Input: arr[] = [12, 35, 1, 10, 34, 1]

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** The largest element of the array is 10 and the second largest element does not exist.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 21:46:29
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int getSecondLargest(int[] arr) {
        // code here
      /*  int x= arr.length;
        int max=-1;
        int smax=1;
        for(int i=0 ; i<x ; i++){
            if(arr[i]>max){
            smax=max;
            max=arr[i];
            }
            else if(arr[i]>smax && arr[i]!=max){
            smax=arr[i];
            }
        }return smax;*/
        
        
        
        
        
        int x=arr.length;
        int smax=-1,max=-1;
        for(int i=0 ; i<x ; i++){
            if(arr[i]>max){
                max=arr[i];
            }
        }
        for(int j=0 ; j<x ; j++){
                    if(arr[j]>smax && arr[j]!=max){
                    smax=arr[j];
                }
        } return smax;
    }
}
```

*Generated on: 12/6/2026, 9:47:09 PM*