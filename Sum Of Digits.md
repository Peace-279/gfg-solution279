## 01. Sum Of Digits

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-digits1742/1)

### Problem Description

**Task:** Given a positive number n. Find the sum of all the digits of n.Examples:Input: n = 687

#### Examples

##### Example 1

- **Output:**
```text
21
```
- **Explanation:** Sum of 12's digits: 1 + 2 = 3

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 14:52:01
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int sumOfDigits(int n) {
        // code here
        int d; 
        int sum=0;
        while(n!=0)
        {
            d=n%10;
            sum=sum+d;
            n/=10;
        }
        return sum;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-05 14:51:10
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int sumOfDigits(int n) {
        // code here
        int d; 
        int sum=0;
        while(n!=0)
        {
            d=n%10;
            sum=sum+d;
            n/=10;
        }
        return sum;
    }
}
```

*Generated on: 12/5/2026, 2:52:39 PM*