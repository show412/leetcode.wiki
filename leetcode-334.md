https://leetcode.com/problems/increasing-triplet-subsequence/description/\
没说是连续的三个数字 只说是不是存在这样一个子串 通过 if 和 else 的逻辑控制来实现
整体是顺序往下走的 当到了 elseif 的时候 肯定是比 c1要大, 当到了 else 的时候肯定是比 c1,c2都大.
非常巧的一种写法

``` 
class Solution {
public:
    bool increasingTriplet(vector<int>& nums) {
        int c1 = INT_MAX, c2 = INT_MAX;
        for (int x : nums) {
            if (x <= c1) {
                c1 = x;           // c1 is min seen so far (it's a candidate for 1st element)
            } else if (x <= c2) { // here when x > c1, i.e. x might be either c2 or c3
                c2 = x;           // x is better than the current c2, store it
            } else {              // here when we have/had c1 < c2 already and x > c2
                return true;      // the increasing subsequence of 3 elements exists
            }
        }
        return false;
    }
}; 
```