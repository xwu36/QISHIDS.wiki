# **EASY**
## 745. Find Smallest Letter Greater Than Target
https://leetcode.com/problems/find-smallest-letter-greater-than-target/description/

**Explanation:**
```
------less than or equal to Target------ || ------ greater than Target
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
------less than------ || ------ equal to and greater than Target
Thus, if condition is (letters[m] < Target)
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