# **EASY**
## 745. Find Smallest Letter Greater Than Target
https://leetcode.com/problems/find-smallest-letter-greater-than-target/description/

**Explanation:**
```
------less than or equal to Target------ || ------greater than Target------ 
Thus, if condition is (letters[m] <= Target)
```
**Code:**
```
    public char nextGreatestLetter(char[] letters, char target) {
        if(letters == null || letters.length == 0) return 'a';
        int n = letters.length;
        int l = 0;
        int r = n;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(letters[m] <= target) l = m + 1;
            else r = m;
        }
        return l == n ? letters[0] : letters[l];
    }
```
## 35. Search Insert Position
https://leetcode.com/problems/search-insert-position/description/

**Explanation:**
```
------less than------ || ------equal to and greater than Target------ 
Thus, if condition is (nums[m] < target)
```
**Code:**
```
    public int searchInsert(int[] nums, int target) {
        if(nums == null || nums.length == 0) return -1;
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] == target) return m;
            else if(nums[m] < target) l = m + 1;
            else r = m;
        }
        return l;
    }
```
## 441. Arranging Coins
https://leetcode.com/problems/arranging-coins/description/

**Explanation:**
```
------less than and equal to------ || ------greater than Target------
Thus, if condition is (m * m < target)
```
**Code:**
```
    public boolean isPerfectSquare(int num) {
        long l = 0;
        long r = num + 1;
        while(l < r){
            long m = (r - l) / 2 + l;
            if(m * m == num) return true;
            if(m * m < num) l = m + 1;
            else r = m;
        }
        return false;
    }
```
## 367. Valid Perfect Square
https://leetcode.com/problems/valid-perfect-square/description/

**Explanation:**
```
------less than------ || ------ equal to and greater than Target------
Thus, if condition is ((1 + m) * m / 2 <= n)
```
**Code:**
```
    public int arrangeCoins(int n) {
        long l = 0;
        long r = (long) n + 1;
        while(l < r){
            long m = (r - l) / 2 + l;
            if((1 + m) * m / 2 <= n) l = m + 1;
            else r = m;
        }
        return (int) l - 1;
    }
```
## 374. Guess Number Higher or Lower
https://leetcode.com/problems/guess-number-higher-or-lower/description/

**Explanation:**
```
------1------ || ------0 and -1------
Thus, if condition is (val == 1)
```
**Code:**
```
    public int guessNumber(int n) {
        int l = 0;
        int r = n;
        while(l < r){
            int m = (r - l) / 2 + l;
            int val = guess(m);
            if(val == 1) l = m + 1;
            else r = m;
        }
        return l;
    }
```
## 475. Heaters
https://leetcode.com/problems/heaters/description/

**Explanation:**
```
------less than------ || ------equal to and greater than Target------ 
Thus, if condition is (heaters[m] < house)
```
**Code:**
```
    public int findRadius(int[] houses, int[] heaters) {
        Arrays.sort(heaters);
        int n = heaters.length;
        int res = 0;
        for(int house : houses){
            int index = equal_greater(house, heaters);
            int left = index == 0 ? Integer.MAX_VALUE : house - heaters[index - 1];
            int right = index == n ? Integer.MAX_VALUE : heaters[index] - house;
            res = Math.max(res, Math.min(left, right));
        }
        return res;
    }
    
    public int equal_greater(int house, int[] heaters){
        int l = 0;
        int r = heaters.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(heaters[m] < house) l = m + 1;
            else r = m;
        }
        return l;
    }
```
## 69. Sqrt(x)
https://leetcode.com/problems/sqrtx/description/

**Explanation:**
```
------less than------ || ------equal to and greater than Target------ 
Thus, if condition is (m * m <= x)
```
**Code:**
```
    public int mySqrt(int x) {
        long l = 0;
        long r = (long) x + 1;
        while(l < r){
            long m = (r - l) / 2 + l;
            if(m * m == x) return (int) m;
            else if(m * m < x) l = m + 1;
            else r = m;
        }
        return (int) l - 1;
    }
```
## 278. First Bad Version
https://leetcode.com/problems/first-bad-version/description/

**Explanation:**
```
------good version------ || ------bad version------ 
Thus, if condition is (!isBadVersion(m))
```
**Code:**
```
    int firstBadVersion(int n) {
        int l = 0;
        int r = n;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(!isBadVersion(m)) l = m + 1;
            else r = m;
        }
        return l;
    }
```
# **MEDIUM**
## 378. Kth Smallest Element in a Sorted Matrix
https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/description/

**Explanation:**
```
[ 1, 9],
[2, 4]
------lower_equal_count < k------ || ------lower_equal_count >= k------ 
Thus, if condition is (!lower_equal_count)
```
**Code:**
```
    public int kthSmallest(int[][] matrix, int k) {
        int n = matrix.length;
        int l = matrix[0][0];
        int r = matrix[n - 1][n - 1] + 1;
        while(l < r){
            int m = (r - l) / 2 + l;
            int count = 0;
            for(int i = 0; i < n; i++){
                count += lower_equal_count(matrix[i], m);
            }
            if(count < k) l = m + 1;
            else r = m;
        }
        return l;
    }
    
    public int lower_equal_count(int[] nums, int target){
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] <= target) l = m + 1;
            else r = m;
        }
        return l;
    }
```