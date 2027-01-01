# 1️⃣ Prefix Sum

**Core Idea:** Precompute cumulative sums to answer range/subarray queries in O(1).

**Used For:**
Range sum, subarray sum = k, equal 0/1 count, divisible sum.

**Template**

`int sum=0; Map<Integer,Integer> map=new HashMap<>(); map.put(0,1);  for(int x:nums){     sum+=x;     if(map.containsKey(sum-k)) count++;     map.put(sum,map.getOrDefault(sum,0)+1); }`

**Popular Questions**

- Two Sum (variation)
- Subarray Sum Equals K
- Continuous Subarray Sum
- Range Sum Query – Immutable
- Contiguous Array

---

# 2️⃣ Two Pointers

**Core Idea:** Shrink search space from both ends.

**Used For:**
Sorted arrays, pair sum, palindrome, dedup.

**Template**

`int l=0,r=n-1; while(l<r){     int s=a[l]+a[r];     if(s==target) break;     if(s<target) l++;     else r--; }`

**Popular Questions**

- Two Sum II
- 3Sum
- Container With Most Water
- Valid Palindrome
- Remove Duplicates from Sorted Array

---

# 3️⃣ Sliding Window

**Core Idea:** Maintain dynamic window satisfying condition.

**Used For:**
Longest/shortest substring/subarray.

**Template**

`int l=0; for(int r=0;r<n;r++){     add(nums[r]);     while(invalid) remove(nums[l++]);     update(); }`

**Popular Questions**

- Longest Substring Without Repeating Characters
- Minimum Window Substring
- Longest Repeating Character Replacement
- Subarray Product < K
- Max Consecutive Ones III

---

# 4️⃣ Fast & Slow Pointers

**Core Idea:** Different speeds to detect cycle or midpoint.

**Used For:**
Cycle detection, middle node.

**Template**

`while(fast!=null && fast.next!=null){     slow=slow.next;     fast=fast.next.next; }`

**Popular Questions**

- Linked List Cycle
- Linked List Cycle II
- Middle of Linked List
- Happy Number
- Find Duplicate Number

---

# 5️⃣ Linked List Reversal

**Core Idea:** Reverse pointers iteratively.

**Used For:**
Reverse whole/part of list.

**Template**

`ListNode prev=null,curr=head; while(curr!=null){     ListNode next=curr.next;     curr.next=prev;     prev=curr;     curr=next; }`

**Popular Questions**

- Reverse Linked List
- Reverse Linked List II
- Palindrome Linked List
- Reorder List
- Swap Nodes in Pairs

---

# 6️⃣ Monotonic Stack

**Core Idea:** Maintain increasing/decreasing stack.

**Used For:**
Next greater/smaller, histogram, span.

**Template**

`Stack<Integer> st=new Stack<>(); for(int i=0;i<n;i++){     while(!st.isEmpty() && nums[st.peek()]<nums[i]){         ans[st.pop()]=nums[i];     }     st.push(i); }`

**Popular Questions**

- Next Greater Element I/II
- Daily Temperatures
- Largest Rectangle in Histogram
- Trapping Rain Water
- Stock Span

---

# 7️⃣ Top K (Heap)

**Core Idea:** Maintain size-k heap.

**Used For:**
K largest/smallest, frequency.

**Template**

`PriorityQueue<Integer> pq=new PriorityQueue<>(); for(int x:nums){     pq.add(x);     if(pq.size()>k) pq.poll(); }`

**Popular Questions**

- Kth Largest Element
- Top K Frequent Elements
- K Closest Points
- Merge K Sorted Lists
- Find Median from Data Stream

---

# 8️⃣ Overlapping Intervals

**Core Idea:** Sort by start, merge overlaps.

**Used For:**
Merge/insert intervals.

**Template**

`Arrays.sort(arr,(a,b)->a[0]-b[0]); for(int[] cur:arr){     if(res.isEmpty()||res.getLast()[1]<cur[0])         res.add(cur);     else         res.getLast()[1]=Math.max(res.getLast()[1],cur[1]); }`

**Popular Questions**

- Merge Intervals
- Insert Interval
- Meeting Rooms I/II
- Non-overlapping Intervals
- Minimum Arrows to Burst Balloons

---

# 9️⃣ Modified Binary Search

**Core Idea:** Binary search on condition space.

**Used For:**
Rotated arrays, first/last, search space.

**Template**

`int l=0,r=n-1; while(l<=r){     int m=l+(r-l)/2;     if(cond) r=m-1;     else l=m+1; }`

**Popular Questions**

- Search in Rotated Sorted Array
- Find Minimum in Rotated Array
- First Bad Version
- Search Insert Position
- Peak Element

---

# 🔟 Binary Tree Traversal

**Core Idea:** DFS traversal orders.

**Template**

`void dfs(TreeNode root){     if(root==null) return;     dfs(root.left);     dfs(root.right); }`

**Popular Questions**

- Inorder Traversal
- Validate BST
- Same Tree
- Invert Binary Tree
- Balanced Binary Tree

---

# 1️⃣1️⃣ DFS (Graph/Tree)

**Core Idea:** Explore deep first with recursion/stack.

**Used For:**
Islands, components, path existence.

**Template**

`void dfs(int i,int j){     if(outOfBound||visited) return;     visited=true;     dfs(neighbor); }`

**Popular Questions**

- Number of Islands
- Max Area of Island
- Clone Graph
- Course Schedule
- Path Sum

---

# 1️⃣2️⃣ BFS

**Core Idea:** Level-order using queue.

**Used For:**
Shortest path (unweighted), level traversal.

**Template**

`Queue<Node> q=new LinkedList<>(); q.add(start); while(!q.isEmpty()){     Node cur=q.poll();     for(Node nei:cur.neighbors)         q.add(nei); }`

**Popular Questions**

- Binary Tree Level Order
- Rotting Oranges
- Word Ladder
- Shortest Path in Binary Matrix
- Course Schedule II

---

# 1️⃣3️⃣ Matrix Traversal

**Core Idea:** Direction vectors for grid movement.

**Template**

`int[][] dir={{1,0},{-1,0},{0,1},{0,-1}}; for(int[] d:dir){     int ni=i+d[0], nj=j+d[1]; }`

**Popular Questions**

- Spiral Matrix
- Set Matrix Zeroes
- Game of Life
- Flood Fill
- Word Search

---

# 1️⃣4️⃣ Backtracking

**Core Idea:** Try → recurse → undo.

**Used For:**
Permutations, combinations, subsets.

**Template**

`void backtrack(List<Integer> temp){     if(done) res.add(copy);     for(choice){         temp.add(choice);         backtrack(temp);         temp.remove(temp.size()-1);     } }`

**Popular Questions**

- Permutations
- Subsets
- Combination Sum
- N-Queens
- Letter Combinations of Phone Number

---

# 1️⃣5️⃣ Dynamic Programming

**Core Idea:** Overlapping subproblems + state relation.

**Steps:**

1. Define state
2. Recurrence
3. Base case
4. Order

**Template (1D)**

`int[] dp=new int[n+1]; dp[0]=base; for(int i=1;i<=n;i++)     dp[i]=f(dp[i-1],...);`

**Popular Questions**

- Climbing Stairs
- House Robber
- Coin Change
- Longest Increasing Subsequence
- Longest Common Subsequence## 1️⃣ Prefix Sum
**Core Idea:** Precompute cumulative sums to answer range/subarray queries in O(1).
**Used For:** Range sum, subarray sum = k, equal 0/1 count, divisible sum.
**Template**
`int sum=0; Map<Integer,Integer> map=new HashMap<>(); map.put(0,1);  for(int x:nums){     sum+=x;     if(map.containsKey(sum-k)) count++;     map.put(sum,map.getOrDefault(sum,0)+1); }`
**Popular Questions**
- Two Sum (variation)
- Subarray Sum Equals K
- Continuous Subarray Sum
- Range Sum Query – Immutable
- Contiguous Array

---
## 2️⃣ Two Pointers
**Core Idea:** Shrink search space from both ends.
**Used For:** Sorted arrays, pair sum, palindrome, dedup.
**Template**
`int l=0,r=n-1; while(l<r){     int s=a[l]+a[r];     if(s==target) break;     if(s<target) l++;     else r--; }`
**Popular Questions**
- Two Sum II
- 3Sum
- Container With Most Water
- Valid Palindrome
- Remove Duplicates from Sorted Array

---
## 3️⃣ Sliding Window
**Core Idea:** Maintain dynamic window satisfying condition.
**Used For:** Longest/shortest substring/subarray.
**Template**
`int l=0; for(int r=0;r<n;r++){     add(nums[r]);     while(invalid) remove(nums[l++]);     update(); }`
**Popular Questions**
- Longest Substring Without Repeating Characters
- Minimum Window Substring
- Longest Repeating Character Replacement
- Subarray Product < K
- Max Consecutive Ones III

---
## 4️⃣ Fast & Slow Pointers
**Core Idea:** Different speeds to detect cycle or midpoint.
**Used For:** Cycle detection, middle node.
**Template**
`while(fast!=null && fast.next!=null){     slow=slow.next;     fast=fast.next.next; }`
**Popular Questions**
- Linked List Cycle
- Linked List Cycle II
- Middle of Linked List
- Happy Number
- Find Duplicate Number

---
## 5️⃣ Linked List Reversal
**Core Idea:** Reverse pointers iteratively.
**Used For:** Reverse whole/part of list.
**Template**
`ListNode prev=null,curr=head; while(curr!=null){     ListNode next=curr.next;     curr.next=prev;     prev=curr;     curr=next; }`
**Popular Questions**
- Reverse Linked List
- Reverse Linked List II
- Palindrome Linked List
- Reorder List
- Swap Nodes in Pairs

---
## 6️⃣ Monotonic Stack
**Core Idea:** Maintain increasing/decreasing stack.
**Used For:** Next greater/smaller, histogram, span.
**Template**
`Stack<Integer> st=new Stack<>(); for(int i=0;i<n;i++){     while(!st.isEmpty() && nums[st.peek()]<nums[i]){         ans[st.pop()]=nums[i];     }     st.push(i); }`
**Popular Questions**
- Next Greater Element I/II
- Daily Temperatures
- Largest Rectangle in Histogram
- Trapping Rain Water
- Stock Span

---
## 7️⃣ Top K (Heap)
**Core Idea:** Maintain size-k heap.
**Used For:** K largest/smallest, frequency.
**Template**
`PriorityQueue<Integer> pq=new PriorityQueue<>(); for(int x:nums){     pq.add(x);     if(pq.size()>k) pq.poll(); }`
**Popular Questions**
- Kth Largest Element
- Top K Frequent Elements
- K Closest Points
- Merge K Sorted Lists
- Find Median from Data Stream

---
## 8️⃣ Overlapping Intervals
**Core Idea:** Sort by start, merge overlaps.
**Used For:** Merge/insert intervals.
**Template**
`Arrays.sort(arr,(a,b)->a[0]-b[0]); for(int[] cur:arr){     if(res.isEmpty()||res.getLast()[1]<cur[0])         res.add(cur);     else         res.getLast()[1]=Math.max(res.getLast()[1],cur[1]); }`
**Popular Questions**
- Merge Intervals
- Insert Interval
- Meeting Rooms I/II
- Non-overlapping Intervals
- Minimum Arrows to Burst Balloons

---
## 9️⃣ Modified Binary Search
**Core Idea:** Binary search on condition space.
**Used For:** Rotated arrays, first/last, search space.
**Template**
`int l=0,r=n-1; while(l<=r){     int m=l+(r-l)/2;     if(cond) r=m-1;     else l=m+1; }`
**Popular Questions**
- Search in Rotated Sorted Array
- Find Minimum in Rotated Array
- First Bad Version
- Search Insert Position
- Peak Element

---
## 🔟 Binary Tree Traversal
**Core Idea:** DFS traversal orders.
**Template**
`void dfs(TreeNode root){     if(root==null) return;     dfs(root.left);     dfs(root.right); }`
**Popular Questions**
- Inorder Traversal
- Validate BST
- Same Tree
- Invert Binary Tree
- Balanced Binary Tree

---
## 1️⃣1️⃣ DFS (Graph/Tree)
**Core Idea:** Explore deep first with recursion/stack.
**Used For:** Islands, components, path existence.
**Template**
`void dfs(int i,int j){     if(outOfBound||visited) return;     visited=true;     dfs(neighbor); }`
**Popular Questions**
- Number of Islands
- Max Area of Island
- Clone Graph
- Course Schedule
- Path Sum

---
## 1️⃣2️⃣ BFS
**Core Idea:** Level-order using queue.
**Used For:** Shortest path (unweighted), level traversal.
**Template**
`Queue<Node> q=new LinkedList<>(); q.add(start); while(!q.isEmpty()){     Node cur=q.poll();     for(Node nei:cur.neighbors)         q.add(nei); }`
**Popular Questions**
- Binary Tree Level Order
- Rotting Oranges
- Word Ladder
- Shortest Path in Binary Matrix
- Course Schedule II

---
## 1️⃣3️⃣ Matrix Traversal
**Core Idea:** Direction vectors for grid movement.
**Template**
`int[][] dir={{1,0},{-1,0},{0,1},{0,-1}}; for(int[] d:dir){     int ni=i+d[0], nj=j+d[1]; }`
**Popular Questions**
- Spiral Matrix
- Set Matrix Zeroes
- Game of Life
- Flood Fill
- Word Search

---
## 1️⃣4️⃣ Backtracking
**Core Idea:** Try → recurse → undo.
**Used For:** Permutations, combinations, subsets.
**Template**
`void backtrack(List<Integer> temp){     if(done) res.add(copy);     for(choice){         temp.add(choice);         backtrack(temp);         temp.remove(temp.size()-1);     } }`
**Popular Questions**
- Permutations
- Subsets
- Combination Sum
- N-Queens
- Letter Combinations of Phone Number

---
## 1️⃣5️⃣ Dynamic Programming
**Core Idea:** Overlapping subproblems + state relation.
**Steps:**
1. Define state
2. Recurrence
3. Base case
4. Order
**Template (1D)**
`int[] dp=new int[n+1]; dp[0]=base; for(int i=1;i<=n;i++)     dp[i]=f(dp[i-1],...);`
**Popular Questions**
- Climbing Stairs
- House Robber
- Coin Change
- Longest Increasing Subsequence
- Longest Common Subsequence
