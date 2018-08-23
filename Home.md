Welcome to the leetcode wiki!

|issue|thought|
|:------:|:------:|
|Find All Duplicates in an Array|非常精妙 每一步都有用 实际把 case 种类考虑全了就好了 no double no position; double position; double no position; double position|
|Non-decreasing Array|https://leetcode.com/problems/non-decreasing-array/solution/ 这个题可以用枚举case的思路解决https://leetcode.com/problems/non-decreasing-array/solution/|
|binary search trees (BST), sometimes called ordered or sorted binary trees|
  20
    /  \
  10    30
       /  \
      5    40
完全二叉树, 右树的值都会大于左树的值如何把一个数组变成完全二叉树(BST)|
|ruby 实现栈的方法|定义一个数组 push 入栈 pop 出栈|
|Design Instagram|https://leetcode.com/discuss/interview-question/124802/Design-Instagram/Design the backend service for instagram. First encountered this question at facebook.
My solution:
Regular distribtued web server / distributed db server architecture with load balancer.
Newsfeed loads partially for each user, only show recent ones first.
Dedidcated servers and caching for users with very high amount of followers (not to clog server with high number of requests for same content)
http://highscalability.com/blog/2011/12/6/instagram-architecture-14-million-users-terabytes-of-photos.html|
|Given an array of integers, return indices of the two numbers such that they add up to a specific target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.

https://leetcode.com/problems/two-sum/solution/|字符循环 看算法复杂度和空间复杂度


def two_sum(nums, target)
  memo = {}
  nums.each_with_index do |num, i|
    remainder = target - num
    return [memo[remainder], i] if memo[remainder]
    memo[num] = i
  end
  raise ArgumentError, "Expected one valid solution"
end|
|数字倒转或者看是否是回文|reverse数字的算法  其实就是模10 拿个位数  除10 拿其他 不停的循环|
|https://leetcode.com/problems/add-two-numbers/solution/

链表每个节点元素求和并放到另一个新链表的节点上去|这里有两个关键点来使生成的链表向前的：
1， 需要一个虚拟链表 利用底层都是同一个节点的引用
2， 新赋值是原值的副本

Note that we use a dummy head to simplify the code. Without a dummy head, you would have to write extra conditional statements to initialize the head's value.
* Time complexity : O(\max(m, n))O(max(m,n)). Assume that mm and nn represents the length of l1l1 and l2l2 respectively, the algorithm above iterates at most \max(m, n)max(m,n) times.
* Space complexity : O(\max(m, n))O(max(m,n)). The length of the new list is at most \max(m,n) + 1max(m,n)+1.

重点code
const before = new ListNode();
  // the tail next node will be before's next node at the same time
  let tail = before;

tail.next = new ListNode(v%10);
    // It's the key, the tail will be a new copy, not different from the origin one.
    // but in this time, the before's next has point to the new tail
    tail = tail.next;|
|链表移除倒数第N的方法|用两个指针 并且这两个指针保持n的距离 当快指针到结尾的时候 慢指针指的就是倒数第N个节点
常用的移动链表的code写法：
let tail = head;
tail = tail.next;|