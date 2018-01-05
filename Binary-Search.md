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
## 287. Find the Duplicate Number
https://leetcode.com/problems/find-the-duplicate-number/description/

**Explanation:**
```
// 1 2 3 4 4 | 5 6
// 0 1 2 3 3 | 5 6
------less than m------ || ------equal to m------ 
Thus, if condition is (count < m)
```
**Code:**
```
     int findDuplicate(vector<int>& nums) {
        int l = 1;
        int r = nums.size() + 1;
        while(l < r){
            int m = (r - l) / 2 + l;
            int count = 0;
            for(auto num : nums)
                if(num < m)
                    count++;
            if(count < m) l = m + 1;
            else r = m;
        }
        return l - 1;
    }  
```
## 300. Longest Increasing Subsequence
https://leetcode.com/problems/longest-increasing-subsequence/description/

**Explanation:**
```
find the first element which is equal to or greater than target
Thus, if condition is LIS[m] < num
```
**Code:**
```
public int lengthOfLIS(int[] nums) {
        if(nums == null || nums.length == 0) return 0;
        int n = nums.length;
        int[] LIS = new int[n];
        int length = 0;
        for(int num : nums){
            int index = equal_greater(LIS, num, length);
            if(index >= length) length++;
            LIS[index] = num;
        }
        return length;
    }
    
    public int equal_greater(int[] LIS, int num, int r){
        int l = 0;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(LIS[m] < num) l = m + 1;
            else r = m;
        }
        return l;
    }  
```
## 162. Find Peak Element
https://leetcode.com/problems/find-peak-element/description/

**Explanation:**
```
------increase------ || ------decrease------ || ------increase------ || ------decrease------ 
Thus, if condition is (nums[m] < nums[m + 1])
```
**Code:**
```
   public int findPeakElement(int[] nums) {
        int n = nums.length;
        int l = 0;
        int r = n - 1;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] < nums[m + 1]) l = m + 1;
            else r = m;
        }
        return l;
    }
```
## 34. Search for a Range
https://leetcode.com/problems/search-for-a-range/description/

**Code:**
```
    public int[] searchRange(int[] nums, int target) {
        if(nums == null || nums.length == 0) return new int[]{-1, -1};
        return new int[]{findLeft(nums, target), findRight(nums, target)};
    }
    
    public int findLeft(int[] nums, int target){
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] < target) l = m + 1;
            else r = m;
        }
        return l == nums.length || nums[l] != target ? -1 : l;
    }
    
    public int findRight(int[] nums, int target){
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] <= target) l = m + 1;
            else r = m;
        }
        return l - 1 == -1 || nums[l - 1] != target ? -1 : l - 1;
    }
```
## 209. Minimum Size Subarray Sum
https://leetcode.com/problems/minimum-size-subarray-sum/description/

**Code:**
```
    public int minSubArrayLen(int s, int[] nums) {
        if(nums == null || nums.length == 0) return 0;
        int n = nums.length;
        int[] sum = new int[n + 1];
        for(int i = 0; i < n; i++)
            sum[i + 1] = sum[i] + nums[i];
        if(sum[n] < s) return 0;
        int len = n;
        for(int i = 1; i <= n; i++){
            int tmp = find_greater_equal(sum, s + sum[i - 1]);
            if(tmp != n + 1 && tmp - i + 1 < len)
                len = tmp - i + 1;
        }
        return len;
    }
    
    int find_greater_equal(int[] nums, int target){
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] < target) l = m + 1;
            else r = m;
        }
        return l;
    }
```
## 34. Search for a Range
https://leetcode.com/problems/search-for-a-range/description/

**Code:**
```
    public int[] searchRange(int[] nums, int target) {
        if(nums == null || nums.length == 0) return new int[]{-1, -1};
        return new int[]{findLeft(nums, target), findRight(nums, target)};
    }
    
    public int findLeft(int[] nums, int target){
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] < target) l = m + 1;
            else r = m;
        }
        return l == nums.length || nums[l] != target ? -1 : l;
    }
    
    public int findRight(int[] nums, int target){
        int l = 0;
        int r = nums.length;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(nums[m] <= target) l = m + 1;
            else r = m;
        }
        return l - 1 == -1 || nums[l - 1] != target ? -1 : l - 1;
    }
```
## 658. Find K Closest Elements
https://leetcode.com/problems/find-k-closest-elements/description/

**Code(C++):**
```
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        int n = arr.size();
        int index = find_equal_greater(arr, x, n);
        int i = index -1, j = index;
        while (k--) {
            (i<0 || (j<arr.size() && abs(arr[i] - x) > abs(arr[j] -x) ) )? j++: i--;
        }
        return vector<int>(arr.begin()+i+1, arr.begin()+j);
    }
    
    int find_equal_greater(vector<int>& arr, int x, int n){
        int l = 0;
        int r = n;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(arr[m] < x) l = m + 1;
            else r = m;
        }
        if(l == n) return n - 1;
        if(l == 0) return 0;
        return arr[l] - x <= x - arr[l - 1] ? l : l - 1;
    }
```
## 74. Search a 2D Matrix
https://leetcode.com/problems/search-a-2d-matrix/description/

**Code:**
```
    public boolean searchMatrix(int[][] matrix, int target) {
        int n = matrix.length;
        if(n == 0) return false;
        int m = matrix[0].length;
        if(m == 0 || matrix[0][0] > target || matrix[n - 1][m - 1] < target) return false;
        int row = findLowerBound(matrix, target, n);
        return binarySearch(matrix, target, row, m);
    }
    
    public int findLowerBound(int[][] matrix, int target, int n){
        int l = 0;
        int r = n;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(matrix[m][0] <= target)
                l = m + 1;
            else
                r = m;
        }
        return l - 1;
    }
    
    public boolean binarySearch(int[][] matrix, int target, int row, int m){
        int l = 0;
        int r = m - 1;
        while(l <= r){
            int mid = (r - l) / 2 + l;
            if(matrix[row][mid] == target)
                return true;
            else if(matrix[row][mid] < target){
                l = mid + 1;
            }else
                r = mid - 1;
        }
        return false;
    }
```
## 300. Longest Increasing Subsequence
https://leetcode.com/problems/h-index-ii/description/

**Explanation:**
```
------less than------ || ------equal to and greater than Target------ 
citations[m] < n - m
```
**Code:**
```
    int hIndex(vector<int>& citations) {
        int n = citations.size();
        if(n == 0) return 0;
        int l = 0;
        int r = n;
        while(l < r){
            int m = (r - l) / 2 + l;
            if(citations[m] < n - m) l = m + 1;
            else r = m;
        }
        return n - l;
    }
```