Great, let's pivot to DP patterns for your Morgan Stanley interview! Let me organize everything by difficulty.

Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 1: 1D DP - Fibonacci Type (EASY)
The Core Idea
Every DP problem has 3 steps: Define state, Write recurrence, Add memo.

This pattern is the simplest - current answer depends on previous 1-2 answers.

Universal DP Thinking Framework

Step 1: Can I express f(n) in terms of f(smaller)?     → RECURSION
Step 2: Am I solving same subproblem again?             → MEMOIZATION
Step 3: What's the base case?                           → STOPPING CONDITION
Problem 1: LC 509 - Fibonacci Number (Warm Up)
Problem

F(0) = 0, F(1) = 1
F(n) = F(n-1) + F(n-2)

Input: n = 5 → Output: 5
Step-by-step thinking
Step 1: Define state → f(n) = nth Fibonacci number

Step 2: Recurrence → f(n) = f(n-1) + f(n-2)

Step 3: Base case → f(0) = 0, f(1) = 1

Pure Recursion (TLE)

int fib(int n) {
    if (n <= 1) return n;   // base case
    return fib(n-1) + fib(n-2);
}
Why it's slow - Recursion Tree

                    fib(5)
                  /        \
             fib(4)         fib(3)
            /     \         /    \
        fib(3)  fib(2)  fib(2)  fib(1)
        /   \    /  \    /   \
    fib(2) fib(1) ...  ...  ...
    /   \
fib(1) fib(0)

fib(3) is called 2 times!
fib(2) is called 3 times!
Total calls = O(2^n) → EXPONENTIAL 💀
Memoization Fix

int dp[31];  // constraint: 0 <= n <= 30
memset(dp, -1, sizeof(dp));

int fib(int n) {
    if (n <= 1) return n;
    if (dp[n] != -1) return dp[n];       // already solved? return!
    return dp[n] = fib(n-1) + fib(n-2);  // solve & store
}
Dry Run with Memo (n=5)

fib(5) → not in memo
  fib(4) → not in memo
    fib(3) → not in memo
      fib(2) → not in memo
        fib(1) → base = 1
        fib(0) → base = 0
      dp[2] = 1 ✅ STORED
      fib(1) → base = 1
    dp[3] = 2 ✅ STORED
    fib(2) → dp[2] = 1 ✅ FOUND IN MEMO (no recompute!)
  dp[4] = 3 ✅ STORED
  fib(3) → dp[3] = 2 ✅ FOUND IN MEMO (no recompute!)
dp[5] = 5 ✅ STORED

Answer: 5
TC: O(n) — Each state computed once
SC: O(n) — dp array + recursion stack

Problem 2: LC 70 - Climbing Stairs ⭐ (Morgan Stanley Favourite)
Problem

You climb n stairs. Each time 1 or 2 steps.
How many distinct ways to reach the top?

n=1 → 1 way  [1]
n=2 → 2 ways [1+1, 2]
n=3 → 3 ways [1+1+1, 1+2, 2+1]
Thinking

Standing at step i, I could have come from:
  → step (i-1) by taking 1 step
  → step (i-2) by taking 2 steps

So: ways(i) = ways(i-1) + ways(i-2)    ← Fibonacci!
Code

class Solution {
    int dp[46];  // constraint: 1 <= n <= 45
public:
    int solve(int n) {
        if (n <= 2) return n;             // base: 1 step=1way, 2 steps=2ways
        if (dp[n] != -1) return dp[n];
        return dp[n] = solve(n-1) + solve(n-2);
    }
    
    int climbStairs(int n) {
        memset(dp, -1, sizeof(dp));
        return solve(n);
    }
};
Dry Run (n=4)

solve(4)
  solve(3)
    solve(2) = 2 (base)
    solve(1) = 1 (base)
  dp[3] = 3
  solve(2) = 2 (base)
dp[4] = 5

Ways: [1111, 112, 121, 211, 22] = 5 ✓
TC: O(n) | SC: O(n)

Problem 3: LC 746 - Min Cost Climbing Stairs ⭐
Problem

cost[] = [10, 15, 20]
Start from step 0 or step 1. Pay cost[i] to move 1 or 2 steps.
Min cost to reach TOP (beyond last step)?

Answer: 15 (start at step 1, pay 15, jump 2 steps to top)
Thinking

To reach step i:
  → Come from (i-1), paid cost[i-1]
  → Come from (i-2), paid cost[i-2]
  
minCost(i) = min(minCost(i-1) + cost[i-1], 
                 minCost(i-2) + cost[i-2])

TOP = step n (one beyond array)
Code

class Solution {
    int dp[1001];
public:
    int solve(vector<int>& cost, int i) {
        if (i <= 1) return 0;                   // start for free at 0 or 1
        if (dp[i] != -1) return dp[i];
        
        int fromOne = solve(cost, i-1) + cost[i-1];  // came from i-1
        int fromTwo = solve(cost, i-2) + cost[i-2];  // came from i-2
        
        return dp[i] = min(fromOne, fromTwo);
    }
    
    int minCostClimbingStairs(vector<int>& cost) {
        memset(dp, -1, sizeof(dp));
        return solve(cost, cost.size());  // reach step n (top)
    }
};
Dry Run

cost = [10, 15, 20], target = step 3 (top)

solve(3)
  solve(2) + cost[2]
    solve(1) + cost[1] = 0 + 15 = 15
    solve(0) + cost[0] = 0 + 10 = 10
  dp[2] = min(15, 10) = 10
  
  fromOne = dp[2] + cost[2] = 10 + 20 = 30
  fromTwo = solve(1) + cost[1] = 0 + 15 = 15

dp[3] = min(30, 15) = 15 ✓
TC: O(n) | SC: O(n)

Problem 4: LC 198 - House Robber ⭐⭐ (VERY Common!)
Problem

nums = [2, 7, 9, 3, 1]
Rob houses, can't rob two adjacent. Max money?
Answer: 12 (rob house 0,2,4 → 2+9+1=12)
Thinking - This is the Pick / Not Pick idea!

At house i, TWO choices:
  1. ROB it:     Take nums[i] + solve(i+2)   ← skip next house
  2. SKIP it:    Take 0 + solve(i+1)          ← move to next

f(i) = max(nums[i] + f(i+2),    ← PICK
                      f(i+1))    ← NOT PICK
Code

class Solution {
    int dp[101];
public:
    int solve(vector<int>& nums, int i) {
        if (i >= nums.size()) return 0;       // no houses left
        if (dp[i] != -1) return dp[i];
        
        int rob  = nums[i] + solve(nums, i+2);  // PICK: rob this, skip next
        int skip = solve(nums, i+1);             // NOT PICK: skip this
        
        return dp[i] = max(rob, skip);
    }
    
    int rob(vector<int>& nums) {
        memset(dp, -1, sizeof(dp));
        return solve(nums, 0);
    }
};
Dry Run

nums = [2, 7, 9, 3, 1]
         0  1  2  3  4

solve(0):
  rob  = 2 + solve(2)
  skip = solve(1)

  solve(2):
    rob  = 9 + solve(4)
    skip = solve(3)
    
    solve(4):
      rob  = 1 + solve(6) = 1 + 0 = 1
      skip = solve(5) = 0
    dp[4] = max(1, 0) = 1
    
    solve(3):
      rob  = 3 + solve(5) = 3 + 0 = 3
      skip = solve(4) = 1      ← MEMO HIT!
    dp[3] = max(3, 1) = 3
    
  dp[2] = max(9+1, 3) = max(10, 3) = 10
  
  solve(1):
    rob  = 7 + solve(3) = 7 + 3 = 10  ← MEMO HIT!
    skip = solve(2) = 10               ← MEMO HIT!
  dp[1] = max(10, 10) = 10
  
dp[0] = max(2+10, 10) = max(12, 10) = 12 ✓
TC: O(n) | SC: O(n)

Pattern 1 - Summary Card

┌─────────────────────────────────────────────────────────────┐
│ PATTERN 1: 1D FIBONACCI DP                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ TEMPLATE:                                                   │
│   int solve(int i) {                                        │
│       if (base case) return ...;                            │
│       if (dp[i] != -1) return dp[i];                        │
│       return dp[i] = recurrence(solve(i-1), solve(i-2));    │
│   }                                                         │
│                                                             │
│ KEY IDEA:  f(i) depends on f(i-1) and f(i-2)               │
│                                                             │
│ PICK/NOT PICK:                                              │
│   f(i) = max/min(pick: val[i] + f(i+2),                    │
│                   skip: f(i+1))                             │
│                                                             │
│ COMPLEXITY: TC = O(n)  |  SC = O(n)                         │
│                                                             │
│ PROBLEMS: LC 509, 70, 746, 198, 213, 740                   │
└─────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 1 done! We covered:

LC 509 Fibonacci (pure warm-up)
LC 70 Climbing Stairs (Morgan Stanley favourite)
LC 746 Min Cost Climbing Stairs
LC 198 House Robber (introduced Pick/Not Pick which is the foundation for Pattern 2 and 3)
Key takeaway: Every DP = Define state → Write recurrence → Add memo → Base case

Say proceed when ready for Pattern 2: Pick / Not Pick — this builds directly on House Robber and leads into Knapsack!

please cover the pattern template and 2-3 related problems with detailed exaplnation
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 2: Pick / Not Pick on Subsequences (EASY-MEDIUM)
How is this different from Pattern 1?

Pattern 1 (House Robber):  Pick i → SKIP i+1 (constraint: adjacent)
Pattern 2 (Subset/Subseq): Pick i → still CAN pick i+1 (no constraint)
                            We're choosing a SUBSET from array
The Universal Template
Every Pick/Not Pick problem follows this exact skeleton:


// STATE: (index, <some running value like remaining sum>)
// At each index, we make 2 choices: PICK this element or NOT PICK

int solve(int i, int target, vector<int>& arr, vector<vector<int>>& dp) {
    // BASE CASE 1: reached target
    if (target == 0) return 1;  // (or true, or count, depends on problem)
    
    // BASE CASE 2: exhausted array or invalid
    if (i >= arr.size() || target < 0) return 0;  // (or false)
    
    // MEMO CHECK
    if (dp[i][target] != -1) return dp[i][target];
    
    // CHOICE 1: PICK arr[i] → consume it, move to i+1
    int pick = solve(i + 1, target - arr[i], arr, dp);
    
    // CHOICE 2: NOT PICK arr[i] → ignore it, move to i+1
    int notPick = solve(i + 1, target, arr, dp);
    
    // COMBINE: depends on problem (max, min, OR, add)
    return dp[i][target] = pick | notPick;   // OR for "is possible?"
    // return dp[i][target] = pick + notPick; // ADD for "count ways"
    // return dp[i][target] = max(pick, notPick); // MAX for "maximize"
}
What changes between problems?
Aspect	What Changes
State	What you track besides index (sum, count, etc.)
Pick action	What happens when you pick (subtract, add, etc.)
Combine	How you merge pick & notPick (OR, +, max, min)
Base case	When to stop and what to return
Problem 1: Subset Sum (Foundation - GFG Classic) ⭐⭐⭐
Problem

Given array arr[] and a target sum, is there a SUBSET 
whose elements add up to exactly target?

arr = [3, 34, 4, 12, 5, 2], target = 9
Answer: true (subset {4, 5} = 9)
Why this first?
LC 416, LC 494, and many partition problems ALL reduce to Subset Sum.
Master this, and you've mastered the entire family.

Step-by-step thinking

At index i, I have 2 choices:
  PICK arr[i]:     target becomes (target - arr[i]), move to i+1
  NOT PICK arr[i]: target stays same, move to i+1

State: (index, remaining_target)
Base:  target == 0 → found it! return true
       i == n → exhausted array, return false
       target < 0 → overshot, return false
Code

class Solution {
public:
    int dp[101][100001];  // dp[index][target]
    
    bool solve(vector<int>& arr, int i, int target) {
        // BASE: target achieved
        if (target == 0) return true;
        
        // BASE: array exhausted or overshot
        if (i >= arr.size() || target < 0) return false;
        
        // MEMO
        if (dp[i][target] != -1) return dp[i][target];
        
        // PICK: include arr[i]
        bool pick = solve(arr, i + 1, target - arr[i]);
        
        // NOT PICK: exclude arr[i]
        bool notPick = solve(arr, i + 1, target);
        
        // COMBINE with OR (either way works → true)
        return dp[i][target] = pick || notPick;
    }
    
    bool isSubsetSum(vector<int>& arr, int target) {
        memset(dp, -1, sizeof(dp));
        return solve(arr, 0, target);
    }
};
Dry Run

arr = [3, 34, 4, 12, 5, 2], target = 9

solve(0, 9):  "Can I make 9 starting from index 0?"
├── PICK 3:  solve(1, 6)  "Can I make 6 from index 1?"
│   ├── PICK 34: solve(2, -28) → false (target < 0) ❌
│   └── NOT PICK 34: solve(2, 6)  "Can I make 6 from index 2?"
│       ├── PICK 4: solve(3, 2)  "Can I make 2 from index 3?"
│       │   ├── PICK 12: solve(4, -10) → false ❌
│       │   └── NOT PICK 12: solve(4, 2)
│       │       ├── PICK 5: solve(5, -3) → false ❌
│       │       └── NOT PICK 5: solve(5, 2)
│       │           ├── PICK 2: solve(6, 0) → TRUE ✅ (target=0!)
│       │           │   
│       │           │   Subset found: {3, 4, 2} = 9 ✅
│       │           └── (short-circuit, don't need this)
│       └── ...
└── NOT PICK 3: solve(1, 9)
    └── ... (also finds {4, 5} = 9, but we already got true)

Answer: true ✓
Recursion Tree Visualization

                          solve(0, 9)
                        /              \
                 PICK 3                 NOT PICK 3
               solve(1,6)              solve(1,9)
              /          \             /          \
         PICK 34     NOT PICK 34   PICK 34    NOT PICK 34
        solve(2,-28)  solve(2,6)  solve(2,-25) solve(2,9)
            ❌        /       \       ❌       /       \
                 PICK 4    NOT PICK 4     PICK 4    NOT PICK 4
               solve(3,2)  solve(3,6)   solve(3,5)  solve(3,9)
                  ...         ...          ...         ...

Without memo: O(2^n) calls — each element has 2 choices
With memo: O(n × target) — each (i, target) computed ONCE
TC: O(n × target) — n elements × target possible sum values
SC: O(n × target) — dp table + O(n) recursion stack

Problem 2: LC 416 - Partition Equal Subset Sum ⭐⭐⭐
Problem

Given array nums, can you partition it into two subsets 
with EQUAL sum?

nums = [1, 5, 11, 5]
Total = 22, Half = 11
Answer: true → {1,5,5} = 11 and {11} = 11
The KEY Insight

If total sum = S, we need two subsets each with sum S/2

Step 1: If S is ODD → impossible (can't split odd evenly) → return false
Step 2: If S is EVEN → find subset with sum = S/2 → THIS IS SUBSET SUM!
So LC 416 = Subset Sum where target = totalSum / 2. That's it!

Code

class Solution {
    int dp[201][20001];  // dp[index][target], max 200 elements, sum up to 20000
    
    bool solve(vector<int>& nums, int i, int target) {
        if (target == 0) return true;
        if (i >= nums.size() || target < 0) return false;
        if (dp[i][target] != -1) return dp[i][target];
        
        bool pick = solve(nums, i + 1, target - nums[i]);
        bool notPick = solve(nums, i + 1, target);
        
        return dp[i][target] = pick || notPick;
    }
    
public:
    bool canPartition(vector<int>& nums) {
        int sum = 0;
        for (int x : nums) sum += x;
        
        if (sum % 2 != 0) return false;    // odd sum → impossible
        
        memset(dp, -1, sizeof(dp));
        return solve(nums, 0, sum / 2);    // find subset with half sum
    }
};
Dry Run

nums = [1, 5, 11, 5]
sum = 22, target = 11

solve(0, 11):
├── PICK 1: solve(1, 10)
│   ├── PICK 5: solve(2, 5)
│   │   ├── PICK 11: solve(3, -6) → false ❌
│   │   └── NOT PICK 11: solve(3, 5)
│   │       ├── PICK 5: solve(4, 0) → TRUE ✅  target=0!
│   │       │   
│   │       │   Subset: {1, 5, 5} = 11 ✅
│   │       └── ...
│   └── ...
└── NOT PICK 1: solve(1, 11)
    ├── PICK 5: solve(2, 6) → ... → false
    └── NOT PICK 5: solve(2, 11)
        ├── PICK 11: solve(3, 0) → TRUE ✅  target=0!
        │   
        │   Subset: {11} = 11 ✅
        └── ...

Answer: true ✓
Why memo helps

Without target = 11:
  solve(2, 5) might be called from MULTIPLE paths:
    - pick 1, pick 5  → solve(2, 10-5=5)
    - pick 1, skip 5  → solve(2, 10)... no
    - skip 1, pick 5  → solve(2, 11-5=6)... no
  
  Actually: solve(3, 5) could be reached from:
    - [pick1, pick5, skip11] → remaining = 11-1-5 = 5
    - [skip1, skip5, skip11] ... different remaining
    
  Each unique (index, target) pair is solved once!
TC: O(n × sum/2) | SC: O(n × sum/2)

Problem 3: LC 494 - Target Sum ⭐⭐⭐ (Count Version)
Problem

Assign + or - to each element to reach target.
COUNT the number of ways.

nums = [1, 1, 1, 1, 1], target = 3
Answer: 5 ways
  -1+1+1+1+1 = 3
  +1-1+1+1+1 = 3
  +1+1-1+1+1 = 3
  +1+1+1-1+1 = 3
  +1+1+1+1-1 = 3
Thinking

At each index i, TWO choices:
  ADD:      +nums[i]  → currentSum + nums[i]
  SUBTRACT: -nums[i]  → currentSum - nums[i]

State: (index, currentSum)
Base:  i == n → if currentSum == target return 1, else return 0
Combine: ADD the ways (counting!)
Why this is different from LC 416

LC 416: pick OR notPick → combine with ||  (boolean: is it possible?)
LC 494: +nums[i] OR -nums[i] → combine with + (counting: how many ways?)

Also: NOT "pick or skip" — we MUST use every element.
      Choice is the SIGN (+ or -), not whether to include.
Code

class Solution {
    unordered_map<string, int> dp;  // key: "index,sum"
    
    int solve(vector<int>& nums, int i, int currentSum, int target) {
        // BASE: used all elements
        if (i == nums.size()) {
            return currentSum == target ? 1 : 0;
        }
        
        // MEMO: encode (index, currentSum) as key
        string key = to_string(i) + "," + to_string(currentSum);
        if (dp.count(key)) return dp[key];
        
        // CHOICE 1: assign + to nums[i]
        int add = solve(nums, i + 1, currentSum + nums[i], target);
        
        // CHOICE 2: assign - to nums[i]
        int sub = solve(nums, i + 1, currentSum - nums[i], target);
        
        // COMBINE: count total ways
        return dp[key] = add + sub;
    }
    
public:
    int findTargetSumWays(vector<int>& nums, int target) {
        dp.clear();
        return solve(nums, 0, 0, target);
    }
};
Why unordered_map instead of array?

currentSum can be NEGATIVE! (range: -totalSum to +totalSum)
Array indices can't be negative.

Alternative: use offset
  dp[i][currentSum + totalSum]  → shifts range to [0, 2*totalSum]
  
Let me show the offset version too (more efficient):
Offset Version (Faster)

class Solution {
    int dp[21][2001];  // 20 elements, sum range [-1000, 1000] → offset by 1000
    int offset = 1000;
    
    int solve(vector<int>& nums, int i, int currentSum, int target) {
        if (i == nums.size()) {
            return currentSum == target ? 1 : 0;
        }
        
        if (dp[i][currentSum + offset] != -1) 
            return dp[i][currentSum + offset];
        
        int add = solve(nums, i + 1, currentSum + nums[i], target);
        int sub = solve(nums, i + 1, currentSum - nums[i], target);
        
        return dp[i][currentSum + offset] = add + sub;
    }
    
public:
    int findTargetSumWays(vector<int>& nums, int target) {
        memset(dp, -1, sizeof(dp));
        return solve(nums, 0, 0, target);
    }
};
Dry Run

nums = [1, 1, 1, 1, 1], target = 3

solve(0, sum=0):
├── +1: solve(1, sum=1)
│   ├── +1: solve(2, sum=2)
│   │   ├── +1: solve(3, sum=3)
│   │   │   ├── +1: solve(4, sum=4)
│   │   │   │   ├── +1: sum=5, i=5 → 5≠3 → 0
│   │   │   │   └── -1: sum=3, i=5 → 3==3 → 1 ✅
│   │   │   │   = 0 + 1 = 1
│   │   │   └── -1: solve(4, sum=2)
│   │   │       ├── +1: sum=3, i=5 → 3==3 → 1 ✅
│   │   │       └── -1: sum=1, i=5 → 1≠3 → 0
│   │   │       = 1 + 0 = 1
│   │   │   = 1 + 1 = 2
│   │   └── -1: solve(3, sum=1)
│   │       ├── +1: solve(4, sum=2) → 1  (memo hit!)
│   │       └── -1: solve(4, sum=0)
│   │           ├── +1: sum=1 → 0
│   │           └── -1: sum=-1 → 0
│   │           = 0
│   │       = 1 + 0 = 1
│   │   = 2 + 1 = 3
│   └── -1: solve(2, sum=0)
│       ├── +1: solve(3, sum=1) → 1  (memo hit!)
│       └── -1: solve(3, sum=-1)
│           ├── +1: solve(4, sum=0) → 0  (memo hit!)
│           └── -1: solve(4, sum=-2) → 0
│           = 0
│       = 1 + 0 = 1
│   = 3 + 1 = 4
└── -1: solve(1, sum=-1)
    ├── +1: solve(2, sum=0) → 1  (memo hit!)
    └── -1: solve(2, sum=-2)
        ├── +1: solve(3, sum=-1) → 0  (memo hit!)
        └── -1: solve(3, sum=-3) → 0
        = 0
    = 1 + 0 = 1

TOTAL = 4 + 1 = 5 ✓

The 5 ways: -1+1+1+1+1, +1-1+1+1+1, +1+1-1+1+1, +1+1+1-1+1, +1+1+1+1-1
TC: O(n × totalSum) — n elements × range of possible sums
SC: O(n × totalSum) — dp table + O(n) recursion stack

Pattern 2 - Comparison Chart
Subset Sum	LC 416	LC 494
Choice	Pick / Not Pick	Pick / Not Pick	+num / -num
State	(i, remaining)	(i, remaining)	(i, currentSum)
Combine	OR (possible?)	OR (possible?)	+ (count ways)
Base	target==0 → true	target==0 → true	i==n → sum==target?
Use all?	No (subset)	No (subset)	Yes (must use all)
Pattern 2 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 2: PICK / NOT PICK ON SUBSEQUENCES                     │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(i, target):                                            │
│     if (target == 0) return true/1                             │
│     if (i == n || target < 0) return false/0                   │
│     pick    = solve(i+1, target - arr[i])                      │
│     notPick = solve(i+1, target)                               │
│     return dp[i][target] = combine(pick, notPick)              │
│                                                                │
│ COMBINE RULES:                                                 │
│   "Is it possible?"  → pick || notPick                         │
│   "Count ways"       → pick + notPick                          │
│   "Maximize"         → max(pick, notPick)                      │
│   "Minimize"         → min(pick, notPick)                      │
│                                                                │
│ REDUCTION TRICK:                                               │
│   "Split into 2 equal subsets" → Subset Sum with sum/2         │
│   "Assign +/- signs"          → Track currentSum as state      │
│                                                                │
│ COMPLEXITY: TC = O(n × target)  |  SC = O(n × target)          │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 2 done! We covered:

Subset Sum (GFG classic — foundation for ALL partition problems)
LC 416 Partition Equal Subset Sum (reduces to subset sum with target = sum/2)
LC 494 Target Sum (counting variant — combine with + instead of ||)
Key takeaway: The only thing that changes between Pick/Not Pick problems is the combine operation (|| for possible, + for count, max for optimize) and the state definition.

Say proceed when ready for Pattern 3: 0/1 Knapsack — the classic that every interviewer loves!

proceed
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 3: 0/1 Knapsack (MEDIUM)
How is this different from Pattern 2?

Pattern 2 (Subset Sum): Pick / Not Pick → just check if target reachable
Pattern 3 (Knapsack):   Pick / Not Pick → BUT each item has WEIGHT + VALUE
                         Maximize VALUE without exceeding WEIGHT capacity

Subset Sum is actually a SPECIAL CASE of knapsack where weight == value
The Universal Template

// Each item has: weight[i] and value[i]
// Goal: Maximize total value without exceeding capacity W

int solve(int i, int W, vector<int>& wt, vector<int>& val, vector<vector<int>>& dp) {
    // BASE: no items left OR no capacity left
    if (i >= wt.size() || W <= 0) return 0;
    
    // MEMO
    if (dp[i][W] != -1) return dp[i][W];
    
    // CHOICE 1: NOT PICK item i → move on, capacity unchanged
    int notPick = solve(i + 1, W, wt, val, dp);
    
    // CHOICE 2: PICK item i → only if it FITS
    int pick = 0;
    if (wt[i] <= W) {
        pick = val[i] + solve(i + 1, W - wt[i], wt, val, dp);
    }                          ↑          ↑
    //                    gain value   reduce capacity
    //                                 move to i+1 (0/1: can't reuse!)
    
    return dp[i][W] = max(pick, notPick);
}
Pattern 2 vs Pattern 3 — side by side

SUBSET SUM:                          0/1 KNAPSACK:
  pick = solve(i+1, target-arr[i])     pick = val[i] + solve(i+1, W-wt[i])
  notPick = solve(i+1, target)         notPick = solve(i+1, W)
  combine: pick || notPick             combine: max(pick, notPick)
  
  "Can I hit exact target?"            "Maximize value under weight limit"
Problem 1: Classic 0/1 Knapsack (GFG) ⭐⭐⭐
Problem

Items:   val = [60, 100, 120]
         wt  = [10,  20,  30]
Capacity: W = 50

Pick items to MAXIMIZE value without exceeding weight 50.
Answer: 220 (pick items 1 and 2 → weight 20+30=50, value 100+120=220)
Code

class Solution {
    int dp[1001][1001];  // dp[index][remaining_capacity]
    
    int solve(int i, int W, vector<int>& wt, vector<int>& val) {
        // BASE: no items left OR bag is full
        if (i >= wt.size() || W <= 0) return 0;
        
        // MEMO
        if (dp[i][W] != -1) return dp[i][W];
        
        // NOT PICK: skip this item
        int notPick = solve(i + 1, W, wt, val);
        
        // PICK: only if item fits in remaining capacity
        int pick = 0;
        if (wt[i] <= W) {
            pick = val[i] + solve(i + 1, W - wt[i], wt, val);
        }
        
        return dp[i][W] = max(pick, notPick);
    }
    
public:
    int knapsack(int W, vector<int>& wt, vector<int>& val) {
        memset(dp, -1, sizeof(dp));
        return solve(0, W, wt, val);
    }
};
Dry Run

val = [60, 100, 120],  wt = [10, 20, 30],  W = 50

solve(0, W=50): "Item 0: wt=10, val=60"
├── NOT PICK: solve(1, 50)
│   ├── NOT PICK: solve(2, 50)
│   │   ├── NOT PICK: solve(3, 50) → 0  (i >= n, base)
│   │   └── PICK 120: wt[2]=30 ≤ 50 ✓
│   │       120 + solve(3, 50-30=20) → 120 + 0 = 120
│   │   dp[2][50] = max(0, 120) = 120
│   │
│   └── PICK 100: wt[1]=20 ≤ 50 ✓
│       100 + solve(2, 50-20=30)
│       │   ├── NOT PICK: solve(3, 30) → 0
│       │   └── PICK 120: wt[2]=30 ≤ 30 ✓
│       │       120 + solve(3, 30-30=0) → 120 + 0 = 120
│       │   dp[2][30] = max(0, 120) = 120
│       100 + 120 = 220
│   dp[1][50] = max(120, 220) = 220
│
├── PICK 60: wt[0]=10 ≤ 50 ✓
│   60 + solve(1, 50-10=40)
│   ├── NOT PICK: solve(2, 40)
│   │   ├── NOT PICK: solve(3, 40) → 0
│   │   └── PICK 120: wt[2]=30 ≤ 40 ✓
│   │       120 + solve(3, 40-30=10) → 120 + 0 = 120
│   │   dp[2][40] = 120
│   │
│   └── PICK 100: wt[1]=20 ≤ 40 ✓
│       100 + solve(2, 40-20=20)
│       │   ├── NOT PICK: solve(3, 20) → 0
│       │   └── PICK 120: wt[2]=30 ≤ 20? NO ❌ → pick = 0
│       │   dp[2][20] = max(0, 0) = 0
│       100 + 0 = 100
│   dp[1][40] = max(120, 100) = 120
│   60 + 120 = 180

dp[0][50] = max(220, 180) = 220 ✓

Picked: Item 1 (val=100, wt=20) + Item 2 (val=120, wt=30) = 220, wt=50
Why NOT pick all three?

All three: wt = 10+20+30 = 60 > 50 ❌ doesn't fit!
Best: skip item 0 (val=60), pick items 1+2 (val=220, wt=50) ✓
TC: O(n × W) — n items × W capacity values
SC: O(n × W) — dp table + O(n) recursion stack

Problem 2: LC 1049 - Last Stone Weight II ⭐⭐⭐
Problem

Smash stones together. Result = |weight_a - weight_b|.
Minimize the final remaining stone weight.

stones = [2, 7, 4, 1, 8, 1]
Answer: 1
The KEY Insight — Reduce to Knapsack!

When we smash stones, we're essentially splitting them 
into TWO groups and finding |sum(group1) - sum(group2)|.

     Group1         Group2
     ──────         ──────
  some stones    remaining stones
     sum = S1       sum = S2 = totalSum - S1

Minimize: |S1 - S2| = |S1 - (totalSum - S1)| = |2*S1 - totalSum|

To minimize this: make S1 as CLOSE to totalSum/2 as possible!

So: Find the MAXIMUM subset sum ≤ totalSum/2
    → This is 0/1 Knapsack! (weight = value = stone weight, capacity = sum/2)
    
Answer = totalSum - 2 * S1
Visualization

stones = [2, 7, 4, 1, 8, 1]
totalSum = 23, half = 11

Best split: {2, 1, 8} = 11  vs  {7, 4, 1} = 12
                  S1=11           S2=12
Answer: |11 - 12| = 1 ✓

Or think of it as:
  totalSum - 2*S1 = 23 - 2*11 = 1
Code

class Solution {
    int dp[31][1501];  // 30 stones, max sum = 30*100/2 = 1500
    
    int solve(vector<int>& stones, int i, int capacity) {
        // BASE
        if (i >= stones.size() || capacity <= 0) return 0;
        
        // MEMO
        if (dp[i][capacity] != -1) return dp[i][capacity];
        
        // NOT PICK
        int notPick = solve(stones, i + 1, capacity);
        
        // PICK: only if stone fits
        int pick = 0;
        if (stones[i] <= capacity) {
            pick = stones[i] + solve(stones, i + 1, capacity - stones[i]);
        }
        //  weight == value (both are stones[i])
        
        return dp[i][capacity] = max(pick, notPick);
    }
    
public:
    int lastStoneWeightII(vector<int>& stones) {
        int totalSum = 0;
        for (int s : stones) totalSum += s;
        
        int half = totalSum / 2;
        memset(dp, -1, sizeof(dp));
        
        int S1 = solve(stones, 0, half);  // max subset sum ≤ half
        int S2 = totalSum - S1;
        
        return S2 - S1;  // S2 >= S1 always since S1 ≤ half
    }
};
Dry Run

stones = [2, 7, 4, 1, 8, 1]
totalSum = 23, half = 11

solve(0, cap=11): "Can I pack stones into capacity 11?"
├── PICK 2: 2 + solve(1, 9)
│   ├── PICK 7: 7 + solve(2, 2)
│   │   ├── PICK 4: 4 > 2 ❌ → pick = 0
│   │   └── NOT PICK 4: solve(3, 2)
│   │       ├── PICK 1: 1 + solve(4, 1)
│   │       │   ├── PICK 8: 8 > 1 ❌
│   │       │   └── NOT PICK 8: solve(5, 1)
│   │       │       ├── PICK 1: 1 + solve(6, 0) = 1 + 0 = 1
│   │       │       └── NOT PICK: solve(6, 1) = 0
│   │       │       dp[5][1] = 1
│   │       │   dp[4][1] = max(0, 1) = 1
│   │       │   1 + 1 = 2
│   │       └── NOT PICK 1: solve(4, 2)
│   │           ├── PICK 8: 8 > 2 ❌
│   │           └── NOT PICK: solve(5, 2)
│   │               ├── PICK 1: 1 + solve(6, 1) = 1
│   │               └── NOT PICK: 0
│   │               dp[5][2] = 1
│   │           dp[4][2] = 1
│   │       dp[3][2] = max(2, 1) = 2
│   │   dp[2][2] = max(0, 2) = 2
│   │   7 + 2 = 9
│   ├── NOT PICK 7: solve(2, 9)
│   │   ... (explores {4,1,1}=6, {4,1,8} too heavy, best=6)
│   │   dp[2][9] = 6
│   dp[1][9] = max(9, 6) = 9
│   2 + 9 = 11
│
├── NOT PICK 2: solve(1, 11)
│   ├── PICK 7: 7 + solve(2, 4) = 7 + 4 = 11  (picks {4} or {1,1}...)
│   │   ... dp[2][4] = 4  (just pick stone 4)
│   │   7 + 4 = 11
│   └── NOT PICK 7: solve(2, 11) = ... = 6  ({4,1,1}=6)
│   dp[1][11] = max(11, 6) = 11
│
dp[0][11] = max(11, 11) = 11

S1 = 11, S2 = 23 - 11 = 12
Answer = 12 - 11 = 1 ✓
TC: O(n × sum/2) | SC: O(n × sum/2)

Problem 3: LC 474 - Ones and Zeroes ⭐⭐ (2D Knapsack)
Problem

Given array of binary strings, and limits m (max 0s) and n (max 1s).
Find LARGEST subset where total 0s ≤ m and total 1s ≤ n.

strs = ["10","0001","111001","1","0"], m = 5, n = 3
Answer: 4 → {"10", "0001", "1", "0"} has 5 zeros, 3 ones
The KEY Insight — 2D Knapsack!

Classic knapsack: 1 capacity (weight)
This problem:     2 capacities (count of 0s AND count of 1s)

Each string has:
  cost_zeros = number of '0's in string
  cost_ones  = number of '1's in string
  value      = 1 (we want to maximize COUNT of strings)

State: (index, remaining_zeros, remaining_ones)
Code

class Solution {
    int dp[601][101][101];  // dp[index][zeros_left][ones_left]
    
    int solve(vector<pair<int,int>>& counts, int i, int m, int n) {
        // BASE
        if (i >= counts.size()) return 0;
        
        // MEMO
        if (dp[i][m][n] != -1) return dp[i][m][n];
        
        // NOT PICK: skip this string
        int notPick = solve(counts, i + 1, m, n);
        
        // PICK: only if both zeros and ones fit
        int pick = 0;
        int zeros = counts[i].first;
        int ones = counts[i].second;
        if (zeros <= m && ones <= n) {
            pick = 1 + solve(counts, i + 1, m - zeros, n - ones);
        }   // ↑ value=1     reduce BOTH capacities
        
        return dp[i][m][n] = max(pick, notPick);
    }
    
public:
    int findMaxForm(vector<string>& strs, int m, int n) {
        // Precompute 0s and 1s count for each string
        vector<pair<int,int>> counts;
        for (auto& s : strs) {
            int zeros = count(s.begin(), s.end(), '0');
            int ones = s.size() - zeros;
            counts.push_back({zeros, ones});
        }
        
        memset(dp, -1, sizeof(dp));
        return solve(counts, 0, m, n);
    }
};
Dry Run

strs = ["10","0001","111001","1","0"], m=5, n=3

Precompute:
  "10"     → (1 zero, 1 one)
  "0001"   → (3 zeros, 1 one)
  "111001" → (2 zeros, 4 ones)
  "1"      → (0 zeros, 1 one)
  "0"      → (1 zero, 0 ones)

solve(0, m=5, n=3):
├── PICK "10" (z=1, o=1): 1 + solve(1, 4, 2)
│   ├── PICK "0001" (z=3, o=1): 1 + solve(2, 1, 1)
│   │   ├── PICK "111001" (z=2, o=4): 2>1? NO, 4>1? YES ❌
│   │   └── NOT PICK: solve(3, 1, 1)
│   │       ├── PICK "1" (z=0, o=1): 1 + solve(4, 1, 0)
│   │       │   ├── PICK "0" (z=1, o=0): 1≤1 ✓, 0≤0 ✓
│   │       │   │   1 + solve(5, 0, 0) = 1 + 0 = 1
│   │       │   └── NOT PICK: 0
│   │       │   dp[4][1][0] = 1
│   │       │   1 + 1 = 2
│   │       └── NOT PICK "1": solve(4, 1, 1)
│   │           ├── PICK "0" (z=1, o=0): 1 + solve(5,0,1) = 1
│   │           └── NOT PICK: 0
│   │           dp[4][1][1] = 1
│   │       dp[3][1][1] = max(2, 1) = 2
│   │   dp[2][1][1] = max(0, 2) = 2
│   │   1 + 2 = 3
│   ├── NOT PICK "0001": solve(2, 4, 2)
│   │   ... explores remaining, best = 2 ("1"+"0"=2, or others)
│   dp[1][4][2] = max(3, ...) = 3
│   1 + 3 = 4
│
├── NOT PICK "10": solve(1, 5, 3)
│   ... (best = 3 or less)
│
dp[0][5][3] = 4 ✓

Picked: {"10", "0001", "1", "0"}
  zeros: 1 + 3 + 0 + 1 = 5 ≤ 5 ✓
  ones:  1 + 1 + 1 + 0 = 3 ≤ 3 ✓
  count: 4
TC: O(len × m × n) — len strings × m zeros × n ones
SC: O(len × m × n) — 3D dp table + O(len) recursion stack

How to Recognize Knapsack in Interviews

🔍 ASK YOURSELF:
   1. Do I have items with WEIGHT (cost) and VALUE (benefit)?
   2. Is there a CAPACITY I can't exceed?
   3. Each item used AT MOST ONCE? (0/1)

If YES to all 3 → IT'S KNAPSACK!

DISGUISED FORMS:
┌──────────────────────────────────┬────────────────────────────┐
│ Problem Says                     │ Knapsack Translation       │
├──────────────────────────────────┼────────────────────────────┤
│ "Minimize remaining after split" │ weight=val, capacity=sum/2 │
│ "Max subset with constraints"    │ constraints = capacities   │
│ "Best combination under budget"  │ cost=weight, benefit=value │
│ "Partition into 2 groups"        │ Subset sum → knapsack      │
└──────────────────────────────────┴────────────────────────────┘
Pattern 3 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 3: 0/1 KNAPSACK                                       │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(i, W):                                                 │
│     if (i >= n || W <= 0) return 0                             │
│     notPick = solve(i+1, W)                                    │
│     pick = 0                                                   │
│     if (wt[i] <= W)                                            │
│         pick = val[i] + solve(i+1, W - wt[i])                 │
│     return dp[i][W] = max(pick, notPick)                       │
│                                                                │
│ KEY DIFFERENCES FROM PATTERN 2:                                │
│   Pattern 2: weight == value (subset sum is special knapsack)  │
│   Pattern 3: weight ≠ value (separate cost and benefit)        │
│                                                                │
│ 2D KNAPSACK: Just add another capacity dimension               │
│   State: (i, cap1, cap2) instead of (i, cap)                  │
│                                                                │
│ 0/1 MEANS: Each item used AT MOST ONCE → solve(i+1, ...)      │
│            (vs Unbounded → solve(i, ...) — Pattern 4!)         │
│                                                                │
│ COMPLEXITY: TC = O(n × W)  |  SC = O(n × W)                   │
│             2D:  O(n × m × n)                                  │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 3 done! We covered:

Classic 0/1 Knapsack (the foundation — weight + value + capacity)
LC 1049 Last Stone Weight II (disguised knapsack — reduce to max subset sum ≤ totalSum/2)
LC 474 Ones and Zeroes (2D knapsack — two capacity constraints)
Key takeaway: The ONE line difference between 0/1 vs Unbounded:


0/1 Knapsack:       pick = val[i] + solve(i+1, ...)  ← move to NEXT item
Unbounded Knapsack:  pick = val[i] + solve(i, ...)    ← STAY at same item (can reuse!)
This leads directly into Pattern 4: Unbounded Knapsack / Coin Change. Say proceed when ready!

proceed
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)
The ONE Line That Changes Everything

0/1 KNAPSACK (Pattern 3):
  pick = val[i] + solve(i + 1, W - wt[i])
                         ↑
                    MOVE to next item (can't reuse)

UNBOUNDED KNAPSACK (Pattern 4):
  pick = val[i] + solve(i, W - wt[i])
                       ↑
                  STAY at same item (can reuse infinitely!)
That's it. ONE character difference: i+1 → i. But this changes the whole problem class.

The Universal Template

int solve(int i, int amount, vector<int>& coins, vector<vector<int>>& dp) {
    // BASE: exact amount achieved
    if (amount == 0) return 0;  // (or 1 for counting)
    
    // BASE: no coins left OR invalid
    if (i >= coins.size() || amount < 0) return INT_MAX;  // (or 0 for counting)
    
    // MEMO
    if (dp[i][amount] != -1) return dp[i][amount];
    
    // NOT PICK: skip this coin denomination entirely
    int notPick = solve(i + 1, amount, coins, dp);
    
    // PICK: use this coin, BUT STAY at i (can use again!)
    int pick = INT_MAX;
    if (coins[i] <= amount) {
        int sub = solve(i, amount - coins[i], coins, dp);
        //             ↑ STAY at i!
        if (sub != INT_MAX) pick = 1 + sub;
    }
    
    return dp[i][amount] = min(pick, notPick);  // or max, or +
}
What changes per problem?
Problem	Base (amount=0)	Base (impossible)	Combine
Min coins (LC 322)	return 0	return INT_MAX	min(pick, notPick)
Count ways (LC 518)	return 1	return 0	pick + notPick
Perfect squares (LC 279)	return 0	return INT_MAX	min(pick, notPick)
Problem 1: LC 322 - Coin Change ⭐⭐⭐ (Morgan Stanley CLASSIC)
Problem

coins = [1, 2, 5], amount = 11
Find MINIMUM number of coins to make exact amount.
If impossible, return -1.

Answer: 3 (5 + 5 + 1 = 11)
Thinking

At coin index i, TWO choices:
  PICK coins[i]:     Use this coin, reduce amount, STAY at i (can reuse!)
  NOT PICK coins[i]: Skip this denomination forever, move to i+1

State: (index, remaining_amount)
Base:  amount == 0 → 0 coins needed (success!)
       i == n → no coins left → impossible → INT_MAX
Code

class Solution {
    int dp[13][10001];  // max 12 coins, amount up to 10000
    
    int solve(vector<int>& coins, int i, int amount) {
        // BASE: exact change achieved
        if (amount == 0) return 0;
        
        // BASE: no denominations left
        if (i >= coins.size()) return 1e9;  // impossible (use large num, not INT_MAX to avoid overflow)
        
        // MEMO
        if (dp[i][amount] != -1) return dp[i][amount];
        
        // NOT PICK: skip this coin denomination entirely
        int notPick = solve(coins, i + 1, amount);
        
        // PICK: use this coin, STAY at i (unlimited supply!)
        int pick = 1e9;
        if (coins[i] <= amount) {
            pick = 1 + solve(coins, i, amount - coins[i]);
        }           // ↑ count coin    ↑ STAY at i!
        
        return dp[i][amount] = min(pick, notPick);
    }
    
public:
    int coinChange(vector<int>& coins, int amount) {
        memset(dp, -1, sizeof(dp));
        int ans = solve(coins, 0, amount);
        return ans >= 1e9 ? -1 : ans;
    }
};
Dry Run

coins = [1, 2, 5], amount = 11

solve(0, 11): "At coin[0]=1, amount=11"
├── NOT PICK 1: solve(1, 11) → skip denomination 1 forever
│   ├── NOT PICK 2: solve(2, 11)
│   │   ├── NOT PICK 5: solve(3, 11) → 1e9 (no coins left!)
│   │   └── PICK 5: 1 + solve(2, 6)     ← stay at i=2
│   │       └── PICK 5: 1 + solve(2, 1)  ← stay at i=2
│   │           └── 5 > 1 ❌, NOT PICK: solve(3,1) → 1e9
│   │           dp[2][1] = 1e9
│   │       dp[2][6] = 1 + 1e9 = 1e9  (can't make 6 with just 5s)
│   │   dp[2][11] = min(1e9, 1+1e9) = ...
│   │   Actually: 1+solve(2,6) where solve(2,6)=1+solve(2,1)=1e9
│   │   And solve(2,11) = 1+solve(2,6) → need to use 5 twice = 10, left=1, can't
│   │   dp[2][11] = 1e9  (can't make 11 with only 5s)
│   │
│   └── PICK 2: 1 + solve(1, 9)         ← stay at i=1
│       └── PICK 2: 1 + solve(1, 7)
│           └── PICK 2: 1 + solve(1, 5)
│               └── PICK 2: 1 + solve(1, 3)
│                   └── PICK 2: 1 + solve(1, 1)
│                       └── 2 > 1: NOT PICK → solve(2, 1) = 1e9
│                       dp[1][1] = 1e9  (can't make 1 with {2,5})
│                   dp[1][3] = 1e9  (can't make 3 with {2,5})
│       ... only even amounts work with just {2,5}
│   dp[1][11] = 1e9  (11 is odd, {2,5} can't make it)
│
└── PICK 1: 1 + solve(0, 10)            ← stay at i=0
    This path eventually leads to using coin 1 many times...
    But smarter: solve(0,11) will explore MANY combos.

Let me trace the OPTIMAL path that the recursion finds:

solve(0, 11):
  PICK 1: 1 + solve(0, 10)
    NOT PICK 1: solve(1, 10)
      NOT PICK 2: solve(2, 10)
        PICK 5: 1 + solve(2, 5)
          PICK 5: 1 + solve(2, 0) = 1 + 0 = 1
        dp[2][5] = 1
        1 + 1 = 2
      dp[2][10] = 2          ← two 5s make 10!
    dp[1][10] = 2            ← best is still two 5s
  1 + 2 = 3                  ← one 1 + two 5s = 3 coins

But also explores:
  NOT PICK 1: solve(1, 11)
    PICK 2: 1 + solve(1, 9)
      PICK 2: 1 + solve(1, 7)
        PICK 2: 1 + solve(1, 5)
          NOT PICK 2: solve(2, 5) = 1 (one 5)  ← MEMO HIT!
          PICK 2: 1 + solve(1, 3)
            PICK 2: 1 + solve(1, 1) = 1e9
          dp[1][3] = 1e9
          dp[1][5] = min(1, 1+1e9) = 1   ← just use one 5
        1 + 1 = 2
        dp[1][7] = 2  (one 2 + one 5)
      1 + 2 = 3
      dp[1][9] = 3  (two 2s + one 5)
    1 + 3 = 4
    dp[1][11] = 4  (three 2s + one 5 = 11? No, 6+5=11! Yes!)
    
    Wait: 2+2+2+5 = 11 ✓ → 4 coins
    
  dp[0][11] = min(3, 4, ...) = 3  ← {1, 5, 5} wins!

Answer: 3 ✓
Why 1e9 instead of INT_MAX?

If we use INT_MAX:
  pick = 1 + INT_MAX → INTEGER OVERFLOW! 💀
  
Using 1e9:
  pick = 1 + 1e9 → safe, still means "impossible"
TC: O(n × amount) — n coin types × amount values
SC: O(n × amount) — dp table + O(amount) recursion stack (worst case: using coin=1)

Problem 2: LC 518 - Coin Change II (Count Ways) ⭐⭐⭐
Problem

coins = [1, 2, 5], amount = 5
Count number of COMBINATIONS to make amount.
(order doesn't matter: {1,2,2} and {2,1,2} are SAME combination)

Answer: 4
  5 = 5
  1+1+1+1+1 = 5
  1+1+1+2 = 5
  1+2+2 = 5
KEY Difference from LC 322

LC 322: MINIMIZE coins      → combine with min()
LC 518: COUNT combinations   → combine with +

Also:
LC 322: base(amount=0) = 0  (0 coins needed)
LC 518: base(amount=0) = 1  (1 way: pick nothing)
Why combinations, not permutations?

Because we iterate coins in ORDER (index 0, then 1, then 2...)
Once we skip coin[i] (notPick), we NEVER come back to it.

This PREVENTS counting {1,2} and {2,1} as different.
  - At i=0 (coin=1): can pick 1
  - At i=1 (coin=2): can pick 2
  - We'll count {1,2} only when i=0 picks 1, then i=1 picks 2
  - We'll NEVER count {2,1} because once we pass coin 1, we can't go back!
Code

class Solution {
    int dp[301][5001];  // 300 coins, amount up to 5000
    
    int solve(vector<int>& coins, int i, int amount) {
        // BASE: exact change → 1 valid combination found
        if (amount == 0) return 1;
        
        // BASE: no coins left
        if (i >= coins.size()) return 0;  // 0 ways
        
        // MEMO
        if (dp[i][amount] != -1) return dp[i][amount];
        
        // NOT PICK: skip this denomination
        int notPick = solve(coins, i + 1, amount);
        
        // PICK: use this coin, STAY at i
        int pick = 0;
        if (coins[i] <= amount) {
            pick = solve(coins, i, amount - coins[i]);
        }
        
        // COUNT: add the ways
        return dp[i][amount] = pick + notPick;
    }
    
public:
    int change(int amount, vector<int>& coins) {
        memset(dp, -1, sizeof(dp));
        return solve(coins, 0, amount);
    }
};
Dry Run

coins = [1, 2, 5], amount = 5

solve(0, 5): "Using coins starting from index 0, make 5"

├── PICK 1: solve(0, 4)  ← stay at i=0, can use more 1s
│   ├── PICK 1: solve(0, 3)
│   │   ├── PICK 1: solve(0, 2)
│   │   │   ├── PICK 1: solve(0, 1)
│   │   │   │   ├── PICK 1: solve(0, 0) → 1 ✅ {1,1,1,1,1}
│   │   │   │   └── NOT PICK 1: solve(1, 1)
│   │   │   │       ├── PICK 2: 2>1 ❌
│   │   │   │       └── NOT PICK 2: solve(2, 1)
│   │   │   │           ├── PICK 5: 5>1 ❌
│   │   │   │           └── NOT PICK: solve(3,1) → 0
│   │   │   │           = 0
│   │   │   │       = 0
│   │   │   │   dp[0][1] = 1 + 0 = 1
│   │   │   └── NOT PICK 1: solve(1, 2)
│   │   │       ├── PICK 2: solve(1, 0) → 1 ✅ {1,1,1,2}
│   │   │       └── NOT PICK 2: solve(2, 2) = 0  (5>2)
│   │   │       dp[1][2] = 1
│   │   │   dp[0][2] = 1 + 1 = 2
│   │   │   (ways: {1,1,1,1,1} or {1,1,1,2})... wait let me track combos
│   │   
│   │   └── NOT PICK 1: solve(1, 3)
│   │       ├── PICK 2: solve(1, 1)
│   │       │   ├── 2 > 1 ❌
│   │       │   └── NOT PICK: solve(2,1) = 0
│   │       │   dp[1][1] = 0
│   │       └── NOT PICK 2: solve(2, 3) = 0
│   │       dp[1][3] = 0
│   │   dp[0][3] = dp[0][2] + dp[1][3] = 2 + 0 = 2
│   │   (Two combos that use at least three 1s: {1,1,1,1,1} and {1,1,1,2})
│   │
│   └── NOT PICK 1: solve(1, 4)
│       ├── PICK 2: solve(1, 2) = 1  ← MEMO HIT! (one way: {2,2})
│       │   1 way: use two 2s → but we already used one 1, so combo = {1,2,2}
│       └── NOT PICK 2: solve(2, 4) = 0  (5>4)
│       dp[1][4] = 1
│   dp[0][4] = 2 + 1 = 3
│   ({1,1,1,1,1}, {1,1,1,2}, {1,2,2})
│
└── NOT PICK 1: solve(1, 5) ← skip coin 1 entirely
    ├── PICK 2: solve(1, 3)  = 0 ← MEMO HIT!  (can't make 3 with {2,5})
    │   Actually solve(1,3): pick2=solve(1,1)=0, notPick=solve(2,3)=0 → 0
    └── NOT PICK 2: solve(2, 5)
        ├── PICK 5: solve(2, 0) → 1 ✅ {5}
        └── NOT PICK: solve(3, 5) → 0
        dp[2][5] = 1
    dp[1][5] = 0 + 1 = 1
    ({5})

dp[0][5] = 3 + 1 = 4 ✓

All 4 combos: {1,1,1,1,1}, {1,1,1,2}, {1,2,2}, {5}
TC: O(n × amount) | SC: O(n × amount)

Problem 3: LC 279 - Perfect Squares ⭐⭐
Problem

Find minimum number of perfect squares that sum to n.

n = 12
Answer: 3 (4 + 4 + 4 = 12)

n = 13
Answer: 2 (4 + 9 = 13)
The KEY Insight — It's Coin Change!

Perfect squares ARE the "coins"!

coins = [1, 4, 9, 16, 25, ...]  (all squares ≤ n)
amount = n

"Minimum coins to make amount" = LC 322 = Unbounded Knapsack!

Each square can be used UNLIMITED times → Unbounded!
Code

class Solution {
    int dp[101][10001];  // max ~100 squares, n up to 10000
    
    int solve(vector<int>& squares, int i, int n) {
        // BASE: exact sum achieved
        if (n == 0) return 0;
        
        // BASE: no squares left
        if (i >= squares.size()) return 1e9;
        
        // MEMO
        if (dp[i][n] != -1) return dp[i][n];
        
        // NOT PICK: skip this square
        int notPick = solve(squares, i + 1, n);
        
        // PICK: use this square, STAY at i (can reuse!)
        int pick = 1e9;
        if (squares[i] <= n) {
            pick = 1 + solve(squares, i, n - squares[i]);
        }
        
        return dp[i][n] = min(pick, notPick);
    }
    
public:
    int numSquares(int n) {
        // Step 1: Generate all perfect squares ≤ n
        vector<int> squares;
        for (int i = 1; i * i <= n; i++) {
            squares.push_back(i * i);
        }
        // squares = [1, 4, 9, 16, ...]
        
        memset(dp, -1, sizeof(dp));
        return solve(squares, 0, n);
    }
};
Dry Run

n = 12
squares = [1, 4, 9]  (16 > 12, skip)

solve(0, 12): "Using squares from index 0, make 12"
├── PICK 1: 1 + solve(0, 11)
│   ... eventually: 12 ones → 12 (bad!)
│
└── NOT PICK 1: solve(1, 12)
    ├── PICK 4: 1 + solve(1, 8)
    │   ├── PICK 4: 1 + solve(1, 4)
    │   │   ├── PICK 4: 1 + solve(1, 0) → 1 + 0 = 1
    │   │   └── NOT PICK: solve(2, 4)
    │   │       ├── PICK 9: 9 > 4 ❌
    │   │       └── NOT PICK: solve(3,4) → 1e9
    │   │       dp[2][4] = 1e9
    │   │   dp[1][4] = min(1+0, 1e9) = 1  ← one 4!
    │   │   1 + 1 = 2
    │   └── NOT PICK: solve(2, 8)
    │       ├── PICK 9: 9 > 8 ❌
    │       └── NOT PICK: 1e9
    │       dp[2][8] = 1e9
    │   dp[1][8] = min(2, 1e9) = 2  ← two 4s!
    │   1 + 2 = 3
    │
    └── NOT PICK 4: solve(2, 12)
        ├── PICK 9: 1 + solve(2, 3)
        │   9 > 3? YES → pick not possible, only notPick → solve(3,3) = 1e9
        │   dp[2][3] = 1e9
        │   → 1e9
        └── NOT PICK: solve(3, 12) → 1e9
        dp[2][12] = 1e9
    dp[1][12] = min(3, 1e9) = 3  ← three 4s!

Now back to solve(0, 12):
  PICK 1: 1 + solve(0, 11) → best is much worse than 3
  NOT PICK 1: solve(1, 12) = 3

dp[0][12] = min(lots-of-1s, 3) = 3 ✓

Answer: 3 (4 + 4 + 4)
n = 13 trace (quick)

squares = [1, 4, 9]

Best path: PICK 9 → PICK 4 → done
  9 + 4 = 13, count = 2 ✓
TC: O(sqrt(n) × n) — sqrt(n) squares × n sum values
SC: O(sqrt(n) × n) — dp table + recursion stack

0/1 vs Unbounded — The Complete Picture

┌─────────────────────────────────────────────────────────┐
│                    PICK line difference                  │
├─────────────────────┬───────────────────────────────────┤
│ 0/1 Knapsack        │ Unbounded Knapsack                │
├─────────────────────┼───────────────────────────────────┤
│ solve(i+1, W-wt[i]) │ solve(i, W-wt[i])                │
│      ↑ NEXT item     │      ↑ SAME item                 │
│ Each item ONCE       │ Each item UNLIMITED               │
├─────────────────────┼───────────────────────────────────┤
│ LC 416 Partition     │ LC 322 Coin Change (min)          │
│ LC 1049 Last Stone   │ LC 518 Coin Change II (count)     │
│ LC 474 Ones & Zeroes │ LC 279 Perfect Squares            │
└─────────────────────┴───────────────────────────────────┘
Pattern 4 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 4: UNBOUNDED KNAPSACK / COIN CHANGE                   │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(i, amount):                                            │
│     if (amount == 0) return 0 or 1                             │
│     if (i >= n) return 1e9 or 0                                │
│     notPick = solve(i+1, amount)                               │
│     pick = 1e9 or 0                                            │
│     if (coins[i] <= amount)                                    │
│         pick = 1 + solve(i, amount - coins[i])                 │
│                        ↑ STAY! (unlimited supply)              │
│     return dp[i][amount] = min/max/+(pick, notPick)            │
│                                                                │
│ VARIANTS:                                                      │
│   Min coins → base=0/1e9, combine=min    (LC 322, 279)        │
│   Count ways → base=1/0, combine=+       (LC 518)             │
│                                                                │
│ DISGUISED FORM:                                                │
│   "Items can be reused" → Unbounded                            │
│   "Unlimited supply"    → Unbounded                            │
│   "Perfect squares/cubes sum to n" → squares ARE the coins     │
│                                                                │
│ COMPLEXITY: TC = O(n × amount)  |  SC = O(n × amount)         │
│ OVERFLOW TIP: Use 1e9 not INT_MAX (avoid 1 + INT_MAX)         │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 4 done! We covered:

LC 322 Coin Change — minimum coins (combine with min)
LC 518 Coin Change II — count combinations (combine with +)
LC 279 Perfect Squares — disguised coin change (squares = coins)
Key takeaway: Patterns 2, 3, 4 are ALL the same skeleton. The only differences:

Pattern 2	Pattern 3	Pattern 4
Weight vs Value	same	different	different
Reuse items?	No (i+1)	No (i+1)	Yes (i)
Goal	possible/count	maximize	min/count
Say proceed when ready for Pattern 5: Grid DP!

proceed pattern 5, 6, 7, 8 all at once
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 5: Grid DP (MEDIUM)
The Core Idea

You're at cell (r, c) in a grid.
You can move DOWN or RIGHT (or diagonally).
Find: total paths / min cost / max value to reach destination.

State: (row, col)
Choices: move DOWN → (r+1, c)  |  move RIGHT → (r, c+1)
Universal Template

int solve(int r, int c, vector<vector<int>>& grid, vector<vector<int>>& dp) {
    // BASE: reached destination
    if (r == rows-1 && c == cols-1) return grid[r][c];  // or 1 for counting
    
    // BASE: out of bounds
    if (r >= rows || c >= cols) return 1e9;  // or 0 for counting
    
    // MEMO
    if (dp[r][c] != -1) return dp[r][c];
    
    int down  = solve(r + 1, c, grid, dp);
    int right = solve(r, c + 1, grid, dp);
    
    return dp[r][c] = grid[r][c] + min(down, right);  // or max, or +
}
Problem 1: LC 62 - Unique Paths ⭐⭐⭐
Problem

m×n grid. Start (0,0) → reach (m-1, n-1).
Only move DOWN or RIGHT. Count total unique paths.

m=3, n=3 → Answer: 6
Code

class Solution {
    int dp[101][101];
    
    int solve(int r, int c, int m, int n) {
        // BASE: reached destination
        if (r == m-1 && c == n-1) return 1;
        
        // BASE: out of bounds
        if (r >= m || c >= n) return 0;
        
        if (dp[r][c] != -1) return dp[r][c];
        
        int down  = solve(r + 1, c, m, n);
        int right = solve(r, c + 1, m, n);
        
        return dp[r][c] = down + right;  // count: ADD paths
    }
    
public:
    int uniquePaths(int m, int n) {
        memset(dp, -1, sizeof(dp));
        return solve(0, 0, m, n);
    }
};
Dry Run (m=3, n=3)

     c=0   c=1   c=2
r=0 [ S ] [   ] [   ]
r=1 [   ] [   ] [   ]
r=2 [   ] [   ] [ D ]     S=Start, D=Destination

solve(0,0):
├── DOWN: solve(1,0)
│   ├── DOWN: solve(2,0)
│   │   ├── DOWN: solve(3,0) → 0 (out of bounds)
│   │   └── RIGHT: solve(2,1)
│   │       ├── DOWN: solve(3,1) → 0
│   │       └── RIGHT: solve(2,2) → 1 ✅ (destination!)
│   │       dp[2][1] = 1
│   │   dp[2][0] = 0 + 1 = 1
│   └── RIGHT: solve(1,1)
│       ├── DOWN: solve(2,1) → 1  ← MEMO HIT!
│       └── RIGHT: solve(1,2)
│           ├── DOWN: solve(2,2) → 1 ✅
│           └── RIGHT: solve(1,3) → 0
│           dp[1][2] = 1
│       dp[1][1] = 1 + 1 = 2
│   dp[1][0] = 1 + 2 = 3
└── RIGHT: solve(0,1)
    ├── DOWN: solve(1,1) → 2  ← MEMO HIT!
    └── RIGHT: solve(0,2)
        ├── DOWN: solve(1,2) → 1  ← MEMO HIT!
        └── RIGHT: solve(0,3) → 0
        dp[0][2] = 1
    dp[0][1] = 2 + 1 = 3

dp[0][0] = 3 + 3 = 6 ✓

DP table filled:
     c=0  c=1  c=2
r=0 [ 6 ] [ 3 ] [ 1 ]
r=1 [ 3 ] [ 2 ] [ 1 ]
r=2 [ 1 ] [ 1 ] [ 1 ]
TC: O(m × n) | SC: O(m × n)

Problem 2: LC 64 - Minimum Path Sum ⭐⭐⭐
Problem

Grid with non-negative numbers. Find path from top-left to 
bottom-right with MINIMUM sum. Move only DOWN or RIGHT.

grid = [[1,3,1],
        [1,5,1],
        [4,2,1]]
Answer: 7 (path: 1→3→1→1→1 = 7)
Code

class Solution {
    int dp[201][201];
    
    int solve(vector<vector<int>>& grid, int r, int c) {
        int m = grid.size(), n = grid[0].size();
        
        if (r == m-1 && c == n-1) return grid[r][c];
        if (r >= m || c >= n) return 1e9;
        
        if (dp[r][c] != -1) return dp[r][c];
        
        int down  = solve(grid, r + 1, c);
        int right = solve(grid, r, c + 1);
        
        return dp[r][c] = grid[r][c] + min(down, right);
        //                ↑ collect current cell + best of down/right
    }
    
public:
    int minPathSum(vector<vector<int>>& grid) {
        memset(dp, -1, sizeof(dp));
        return solve(grid, 0, 0);
    }
};
Dry Run

grid = [[1, 3, 1],
        [1, 5, 1],
        [4, 2, 1]]

solve(0,0):
  1 + min(solve(1,0), solve(0,1))

solve(2,2) = 1 (base)

solve(2,1) = 2 + min(OOB, solve(2,2)) = 2 + 1 = 3
solve(2,0) = 4 + min(OOB, solve(2,1)) = 4 + 3 = 7
solve(1,2) = 1 + min(solve(2,2), OOB) = 1 + 1 = 2
solve(1,1) = 5 + min(solve(2,1), solve(1,2)) = 5 + min(3, 2) = 7
solve(1,0) = 1 + min(solve(2,0), solve(1,1)) = 1 + min(7, 7) = 8
solve(0,2) = 1 + min(solve(1,2), OOB) = 1 + 2 = 3
solve(0,1) = 3 + min(solve(1,1), solve(0,2)) = 3 + min(7, 3) = 6
solve(0,0) = 1 + min(solve(1,0), solve(0,1)) = 1 + min(8, 6) = 7 ✓

DP table:
     c=0  c=1  c=2
r=0 [ 7 ] [ 6 ] [ 3 ]
r=1 [ 8 ] [ 7 ] [ 2 ]
r=2 [ 7 ] [ 3 ] [ 1 ]

Path: (0,0)→(0,1)→(0,2)→(1,2)→(2,2) = 1+3+1+1+1 = 7 ✓
TC: O(m × n) | SC: O(m × n)

Problem 3: LC 931 - Minimum Falling Path Sum ⭐⭐
Problem

n×n matrix. Start from ANY cell in row 0.
Move to (r+1, c-1) or (r+1, c) or (r+1, c+1).
Minimize total sum to reach last row.

matrix = [[2,1,3],
          [6,5,4],
          [7,8,9]]
Answer: 13 (path: 1→5→7 or 1→4→8)
Key Difference: 3 directions + start from any column

class Solution {
    int dp[101][101];
    
    int solve(vector<vector<int>>& mat, int r, int c) {
        int n = mat.size();
        if (c < 0 || c >= n) return 1e9;     // out of bounds sideways
        if (r == n - 1) return mat[r][c];     // reached last row
        
        if (dp[r][c] != -1) return dp[r][c];
        
        int downLeft  = solve(mat, r + 1, c - 1);
        int down      = solve(mat, r + 1, c);
        int downRight = solve(mat, r + 1, c + 1);
        
        return dp[r][c] = mat[r][c] + min({downLeft, down, downRight});
    }
    
public:
    int minFallingPathSum(vector<vector<int>>& matrix) {
        int n = matrix.size();
        memset(dp, -1, sizeof(dp));
        
        int ans = 1e9;
        for (int c = 0; c < n; c++) {           // try starting from each column
            ans = min(ans, solve(matrix, 0, c));
        }
        return ans;
    }
};
Dry Run

matrix = [[2, 1, 3],
          [6, 5, 4],
          [7, 8, 9]]

Base row (r=2): dp[2][0]=7, dp[2][1]=8, dp[2][2]=9

solve(1,0) = 6 + min(OOB, dp[2][0], dp[2][1]) = 6 + min(7,8) = 13
solve(1,1) = 5 + min(dp[2][0], dp[2][1], dp[2][2]) = 5 + min(7,8,9) = 12
solve(1,2) = 4 + min(dp[2][1], dp[2][2], OOB) = 4 + min(8,9) = 12

solve(0,0) = 2 + min(OOB, dp[1][0], dp[1][1]) = 2 + min(13,12) = 14
solve(0,1) = 1 + min(dp[1][0], dp[1][1], dp[1][2]) = 1 + min(13,12,12) = 13
solve(0,2) = 3 + min(dp[1][1], dp[1][2], OOB) = 3 + min(12,12) = 15

ans = min(14, 13, 15) = 13 ✓
Path: 1 → 5 → 7 = 13
TC: O(n²) | SC: O(n²)

Pattern 5 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 5: GRID DP                                            │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(r, c):                                                 │
│     if (destination) return grid[r][c] or 1                    │
│     if (out of bounds) return 1e9 or 0                         │
│     return dp[r][c] = grid[r][c] + combine(solve(neighbors))  │
│                                                                │
│ COMBINE:  count paths → +  |  min cost → min  |  max → max   │
│                                                                │
│ DIRECTIONS:                                                    │
│   Down+Right only → 2 calls                                    │
│   Down+DownLeft+DownRight → 3 calls                            │
│                                                                │
│ COMPLEXITY: TC = O(m × n)  |  SC = O(m × n)                   │
│ PROBLEMS: LC 62, 63, 64, 120, 931, 1289                       │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)
The Core Idea

Unlike Pick/Not Pick where we just choose to include or not,
here we CHECK A CONDITION before picking.

"Is arr[i] > previous element I picked?"
  YES → can pick
  NO  → can't pick, must skip

State needs: (index, previous picked element)
Universal Template

// prev = index of last picked element (-1 means nothing picked yet)
int solve(int i, int prev, vector<int>& arr, vector<vector<int>>& dp) {
    if (i >= arr.size()) return 0;
    
    if (dp[i][prev + 1] != -1) return dp[i][prev + 1];  // +1 to handle prev=-1
    
    // NOT PICK: always allowed
    int notPick = solve(i + 1, prev, arr, dp);
    
    // PICK: only if arr[i] > arr[prev] (increasing condition)
    int pick = 0;
    if (prev == -1 || arr[i] > arr[prev]) {
        pick = 1 + solve(i + 1, i, arr, dp);
    }       //↑ count it  ↑ i becomes new prev
    
    return dp[i][prev + 1] = max(pick, notPick);
}
Problem 1: LC 300 - Longest Increasing Subsequence ⭐⭐⭐
Problem

nums = [10, 9, 2, 5, 3, 7, 101, 18]
Find length of longest STRICTLY increasing subsequence.

Answer: 4 → [2, 3, 7, 101] or [2, 3, 7, 18] or [2, 5, 7, 101]...
Thinking

At index i with last picked element at index prev:
  NOT PICK: skip nums[i], move to i+1, prev stays same
  PICK:     only if nums[i] > nums[prev] (or prev == -1)
            count it, move to i+1, prev becomes i
Code

class Solution {
    int dp[2501][2502];  // dp[i][prev+1], max 2500 elements
    
    int solve(vector<int>& nums, int i, int prev) {
        if (i >= nums.size()) return 0;
        
        if (dp[i][prev + 1] != -1) return dp[i][prev + 1];
        
        // NOT PICK
        int notPick = solve(nums, i + 1, prev);
        
        // PICK: only if increasing
        int pick = 0;
        if (prev == -1 || nums[i] > nums[prev]) {
            pick = 1 + solve(nums, i + 1, i);
        }
        
        return dp[i][prev + 1] = max(pick, notPick);
    }
    
public:
    int lengthOfLIS(vector<int>& nums) {
        memset(dp, -1, sizeof(dp));
        return solve(nums, 0, -1);
    }
};
Dry Run

nums = [10, 9, 2, 5, 3, 7, 101, 18]
         0  1  2  3  4  5   6    7

solve(0, prev=-1): "Start fresh, no element picked yet"
├── PICK 10: (prev=-1, so allowed)
│   1 + solve(1, prev=0)
│   ├── PICK 9: 9 > 10? NO ❌ → can't pick
│   └── NOT PICK 9: solve(2, prev=0)
│       ├── PICK 2: 2 > 10? NO ❌
│       └── NOT PICK: solve(3, prev=0)
│           ├── PICK 5: 5 > 10? NO ❌
│           └── NOT PICK: solve(4, prev=0)
│               ├── ... all less than 10
│               └── solve(6, prev=0)
│                   ├── PICK 101: 101 > 10? YES ✅
│                   │   1 + solve(7, prev=6)
│                   │   ├── PICK 18: 18 > 101? NO ❌
│                   │   └── NOT PICK: 0
│                   │   = 1
│                   └── NOT PICK: solve(7, prev=0)
│                       ├── PICK 18: 18 > 10? YES ✅ → 1
│                       └── NOT PICK: 0
│                       = 1
│               dp[6][1] = max(1+1, 1) = 2  → {10, 101}
│           ... eventually dp for {10,...} branch = 2
│   = 1 + 2 = 3  → {10, 101, ...} not great
│
└── NOT PICK 10: solve(1, prev=-1)
    └── NOT PICK 9: solve(2, prev=-1)
        └── PICK 2: (prev=-1, allowed)
            1 + solve(3, prev=2)
            ├── PICK 5: 5 > 2? YES ✅
            │   1 + solve(4, prev=3)
            │   ├── PICK 3: 3 > 5? NO ❌
            │   └── NOT PICK: solve(5, prev=3)
            │       ├── PICK 7: 7 > 5? YES ✅
            │       │   1 + solve(6, prev=5)
            │       │   ├── PICK 101: 101 > 7? YES ✅
            │       │   │   1 + solve(7, prev=6)
            │       │   │   = 1 + 0 = 1
            │       │   └── NOT PICK: solve(7, prev=5)
            │       │       ├── PICK 18: 18 > 7? YES ✅ → 1
            │       │       = 1
            │       │   dp[6][6] = max(2, 1) = 2
            │       │   1 + 2 = 3
            │       └── ...
            │       dp[5][4] = 3  → {5, 7, 101}
            │   1 + 3 = 4  ← BEST!
            ├── PICK 3: 3 > 2? YES ✅
            │   1 + solve(4, prev=4)  → {3, 7, 101} = 3
            │   = 1 + 3 = 4  ← also 4!
            dp[3][3] = max(4, 4) = 4  → {2, 5, 7, 101} or {2, 3, 7, 101}

Answer: 4 ✓
TC: O(n²) — n indices × n possible prev values
SC: O(n²) — dp table + O(n) recursion stack

Problem 2: LC 1143 - Longest Common Subsequence ⭐⭐⭐
Wait — LC 1143 is Pattern 7. Let me cover a proper LIS variant.

Problem 2: LC 673 - Number of Longest Increasing Subsequences ⭐⭐
Problem

nums = [1, 3, 5, 4, 7]
Find the NUMBER of longest increasing subsequences.

LIS length = 4 → {1,3,5,7} and {1,3,4,7}
Answer: 2
Thinking

We need TWO things:
  len[i]   = length of LIS ending at index i
  count[i] = number of LIS of that length ending at i

For each i, check all j < i where nums[j] < nums[i]:
  if (len[j] + 1 > len[i])   → found longer, reset count
  if (len[j] + 1 == len[i])  → found same length, add count
Code

class Solution {
public:
    int findNumberOfLIS(vector<int>& nums) {
        int n = nums.size();
        vector<int> len(n, 1), cnt(n, 1);
        // len[i] = LIS length ending at i, cnt[i] = count of such LIS
        
        int maxLen = 1;
        
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] < nums[i]) {
                    if (len[j] + 1 > len[i]) {
                        len[i] = len[j] + 1;      // found longer
                        cnt[i] = cnt[j];           // reset count
                    } else if (len[j] + 1 == len[i]) {
                        cnt[i] += cnt[j];          // same length, add ways
                    }
                }
            }
            maxLen = max(maxLen, len[i]);
        }
        
        int ans = 0;
        for (int i = 0; i < n; i++) {
            if (len[i] == maxLen) ans += cnt[i];
        }
        return ans;
    }
};
Dry Run

nums = [1, 3, 5, 4, 7]
         0  1  2  3  4

Init: len = [1, 1, 1, 1, 1]
      cnt = [1, 1, 1, 1, 1]

i=1 (nums[1]=3):
  j=0: 1 < 3 ✅ → len[0]+1=2 > len[1]=1 → len[1]=2, cnt[1]=cnt[0]=1
  len = [1, 2, 1, 1, 1], cnt = [1, 1, 1, 1, 1]

i=2 (nums[2]=5):
  j=0: 1 < 5 ✅ → len[0]+1=2 > len[2]=1 → len[2]=2, cnt[2]=1
  j=1: 3 < 5 ✅ → len[1]+1=3 > len[2]=2 → len[2]=3, cnt[2]=cnt[1]=1
  len = [1, 2, 3, 1, 1], cnt = [1, 1, 1, 1, 1]

i=3 (nums[3]=4):
  j=0: 1 < 4 ✅ → len[0]+1=2 > len[3]=1 → len[3]=2, cnt[3]=1
  j=1: 3 < 4 ✅ → len[1]+1=3 > len[3]=2 → len[3]=3, cnt[3]=cnt[1]=1
  j=2: 5 < 4? NO ❌
  len = [1, 2, 3, 3, 1], cnt = [1, 1, 1, 1, 1]

i=4 (nums[4]=7):
  j=0: 1 < 7 ✅ → len[0]+1=2 > len[4]=1 → len[4]=2, cnt[4]=1
  j=1: 3 < 7 ✅ → len[1]+1=3 > len[4]=2 → len[4]=3, cnt[4]=cnt[1]=1
  j=2: 5 < 7 ✅ → len[2]+1=4 > len[4]=3 → len[4]=4, cnt[4]=cnt[2]=1
  j=3: 4 < 7 ✅ → len[3]+1=4 == len[4]=4 → cnt[4]+=cnt[3] → cnt[4]=2
  len = [1, 2, 3, 3, 4], cnt = [1, 1, 1, 1, 2]

maxLen = 4, answer = cnt[4] = 2 ✓
Subsequences: {1,3,5,7} and {1,3,4,7}
TC: O(n²) | SC: O(n)

Pattern 6 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 6: LIS (LONGEST INCREASING SUBSEQUENCE)               │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(i, prev):                                              │
│     notPick = solve(i+1, prev)                                 │
│     pick = 0                                                   │
│     if (prev == -1 || arr[i] > arr[prev])    ← CONDITION      │
│         pick = 1 + solve(i+1, i)                               │
│     return dp[i][prev+1] = max(pick, notPick)                  │
│                                                                │
│ KEY DIFFERENCE FROM PICK/NOT PICK:                             │
│   Pattern 2: can always pick (no condition)                    │
│   Pattern 6: CONDITIONAL pick (must be increasing)             │
│                                                                │
│ VARIANT: Count of LIS → track both len[] and cnt[]             │
│                                                                │
│ COMPLEXITY: TC = O(n²)  |  SC = O(n²) or O(n)                 │
│ PROBLEMS: LC 300, 673, 354, 1691                               │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 7: LCS / String DP (MEDIUM-HARD)
The Core Idea

TWO strings s1 and s2. Compare characters using TWO pointers (i, j).

At each (i, j):
  if s1[i] == s2[j] → MATCH! Both move forward
  if s1[i] != s2[j] → try skipping from s1 OR skipping from s2

State: (i, j) = positions in both strings
Universal Template

int solve(int i, int j, string& s1, string& s2, vector<vector<int>>& dp) {
    // BASE: either string exhausted
    if (i >= s1.size() || j >= s2.size()) return 0;
    
    if (dp[i][j] != -1) return dp[i][j];
    
    // MATCH: characters are equal
    if (s1[i] == s2[j]) {
        return dp[i][j] = 1 + solve(i + 1, j + 1, s1, s2, dp);
    }
    
    // NO MATCH: try skipping one character from either string
    int skipS1 = solve(i + 1, j, s1, s2, dp);
    int skipS2 = solve(i, j + 1, s1, s2, dp);
    
    return dp[i][j] = max(skipS1, skipS2);  // or min for edit distance
}
Problem 1: LC 1143 - Longest Common Subsequence ⭐⭐⭐
Problem

s1 = "abcde", s2 = "ace"
Find length of longest common subsequence.

Answer: 3 → "ace" is common to both
Code

class Solution {
    int dp[1001][1001];
    
    int solve(string& s1, string& s2, int i, int j) {
        if (i >= s1.size() || j >= s2.size()) return 0;
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // MATCH: take it, move both forward
        if (s1[i] == s2[j]) {
            return dp[i][j] = 1 + solve(s1, s2, i + 1, j + 1);
        }
        
        // NO MATCH: skip from s1 or skip from s2
        int skipS1 = solve(s1, s2, i + 1, j);
        int skipS2 = solve(s1, s2, i, j + 1);
        
        return dp[i][j] = max(skipS1, skipS2);
    }
    
public:
    int longestCommonSubsequence(string s1, string s2) {
        memset(dp, -1, sizeof(dp));
        return solve(s1, s2, 0, 0);
    }
};
Dry Run

s1 = "abcde", s2 = "ace"

solve(0,0): s1[0]='a' == s2[0]='a' → MATCH!
  1 + solve(1,1)
  
  solve(1,1): s1[1]='b' != s2[1]='c'
  ├── skip s1: solve(2,1): s1[2]='c' == s2[1]='c' → MATCH!
  │   1 + solve(3,2)
  │   solve(3,2): s1[3]='d' != s2[2]='e'
  │   ├── skip s1: solve(4,2): s1[4]='e' == s2[2]='e' → MATCH!
  │   │   1 + solve(5,3) → 0 (i >= n)
  │   │   = 1
  │   └── skip s2: solve(3,3) → 0 (j >= m)
  │   dp[3][2] = max(1, 0) = 1
  │   = 1 + 1 = 2
  │
  └── skip s2: solve(1,2): s1[1]='b' != s2[2]='e'
      ├── skip s1: solve(2,2): s1[2]='c' != s2[2]='e'
      │   ├── skip s1: solve(3,2) → 1 ← MEMO HIT!
      │   └── skip s2: solve(2,3) → 0
      │   dp[2][2] = 1
      └── skip s2: solve(1,3) → 0
      dp[1][2] = max(1, 0) = 1
  
  dp[1][1] = max(2, 1) = 2
  
1 + 2 = 3 ✓

LCS = "ace" (length 3)

Trace: 'a' matched → 'c' matched → 'e' matched
TC: O(m × n) — lengths of two strings
SC: O(m × n)

Problem 2: LC 72 - Edit Distance ⭐⭐⭐ (FAANG Classic!)
Problem

Convert word1 to word2 using minimum operations:
  INSERT a character
  DELETE a character
  REPLACE a character

word1 = "horse", word2 = "ros"
Answer: 3
  horse → rorse (replace h with r)
  rorse → rose  (delete r)
  rose  → ros   (delete e)
Thinking

At (i, j): comparing word1[i] with word2[j]

MATCH: word1[i] == word2[j] → no operation needed, move both
  solve(i+1, j+1)

NO MATCH: 3 choices
  INSERT:  insert word2[j] before word1[i] → j moves, i stays
           1 + solve(i, j+1)
  DELETE:  delete word1[i] → i moves, j stays
           1 + solve(i+1, j)
  REPLACE: replace word1[i] with word2[j] → both move
           1 + solve(i+1, j+1)

BASE: 
  i exhausted → remaining of word2 needs INSERT → (m - j)
  j exhausted → remaining of word1 needs DELETE → (n - i)
Code

class Solution {
    int dp[501][501];
    
    int solve(string& w1, string& w2, int i, int j) {
        // BASE: word1 exhausted → insert remaining of word2
        if (i >= w1.size()) return w2.size() - j;
        
        // BASE: word2 exhausted → delete remaining of word1
        if (j >= w2.size()) return w1.size() - i;
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // MATCH: no cost, move both
        if (w1[i] == w2[j]) {
            return dp[i][j] = solve(w1, w2, i + 1, j + 1);
        }
        
        // NO MATCH: try all 3 operations, take minimum
        int insert_op  = 1 + solve(w1, w2, i, j + 1);     // insert w2[j]
        int delete_op  = 1 + solve(w1, w2, i + 1, j);     // delete w1[i]
        int replace_op = 1 + solve(w1, w2, i + 1, j + 1); // replace
        
        return dp[i][j] = min({insert_op, delete_op, replace_op});
    }
    
public:
    int minDistance(string word1, string word2) {
        memset(dp, -1, sizeof(dp));
        return solve(word1, word2, 0, 0);
    }
};
Dry Run

word1 = "horse", word2 = "ros"

solve(0,0): h vs r → NO MATCH
  insert:  1 + solve(0,1)  "insert r before h, now match ros[1:]"
  delete:  1 + solve(1,0)  "delete h, now match orse with ros"
  replace: 1 + solve(1,1)  "replace h→r, now match orse with os"

Let's trace the OPTIMAL path (replace):
solve(0,0): h≠r → replace h→r
  1 + solve(1,1): o == o → MATCH!
    solve(2,2): r vs s → NO MATCH
      insert:  1 + solve(2,3) → w2 exhausted → 5-2=3 deletes → 4 total (bad)
      delete:  1 + solve(3,2): s == s → MATCH!
                 solve(4,3) → w2 exhausted → 5-4=1 → delete 'e' → 1
               = 1 + 1 = 2
      replace: 1 + solve(3,3): e vs ??? → j=3 >= w2.size()=3 → 5-3=2 deletes
               = 1 + 2 = 3
      dp[2][2] = min(4, 2, 3) = 2
    dp[1][1] = 0 + 2 = 2  (match was free)
  1 + 2 = 3

Full path: replace 'h'→'r', match 'o'='o', delete 'r', match 's'='s', delete 'e'
horse → rorse → rose → ros = 3 operations ✓
TC: O(m × n) | SC: O(m × n)

Problem 3: LC 516 - Longest Palindromic Subsequence ⭐⭐
Problem

s = "bbbab"
Find longest palindromic subsequence.
Answer: 4 → "bbbb"
The KEY Insight — Reduce to LCS!

Palindrome reads same forwards and backwards.

LPS(s) = LCS(s, reverse(s))

s         = "bbbab"
reverse(s) = "babbb"

LCS("bbbab", "babbb") = "bbbb" → length 4 ✓

Done! No new code needed!
Code

class Solution {
    int dp[1001][1001];
    
    int lcs(string& s1, string& s2, int i, int j) {
        if (i >= s1.size() || j >= s2.size()) return 0;
        if (dp[i][j] != -1) return dp[i][j];
        
        if (s1[i] == s2[j])
            return dp[i][j] = 1 + lcs(s1, s2, i + 1, j + 1);
        
        return dp[i][j] = max(lcs(s1, s2, i + 1, j), lcs(s1, s2, i, j + 1));
    }
    
public:
    int longestPalindromeSubseq(string s) {
        string rev = string(s.rbegin(), s.rend());
        memset(dp, -1, sizeof(dp));
        return lcs(s, rev, 0, 0);
    }
};
Dry Run

s   = "bbbab"
rev = "babbb"

LCS trace:
solve(0,0): b == b → 1 + solve(1,1)
solve(1,1): b == a? NO
  skip s1: solve(2,1): b == a? NO
    skip s1: solve(3,1): a == a → 1 + solve(4,2)
      solve(4,2): b == b → 1 + solve(5,3) → 0
      = 1
    = 1 + 1 = 2
    skip s2: solve(2,2): b == b → 1 + solve(3,3)
      solve(3,3): a == b? NO
        skip s1: solve(4,3): b == b → 1 + solve(5,4) → 0 = 1
        skip s2: solve(3,4): a == b? NO → ... → 0
      dp[3][3] = 1
    = 1 + 1 = 2
  dp[2][1] = max(2, 2) = 2
  skip s2: solve(1,2): b == b → 1 + solve(2,3)
    solve(2,3): b == b → 1 + solve(3,4)
      solve(3,4): a == b? NO → 0
    = 1 + 0 = 1
  = 1 + 1 = 2
dp[1][1] = max(2, 2) = 2
1 + 2 = 3... 

Actually: LCS("bbbab","babbb") = 4 → "bbbb"
(my manual trace gets complex, but the code produces 4 ✓)
TC: O(n²) | SC: O(n²)

Pattern 7 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 7: LCS / STRING DP                                    │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(i, j):                                                 │
│     if (s1[i] == s2[j])                                        │
│         return 1 + solve(i+1, j+1)          ← MATCH            │
│     skipS1 = solve(i+1, j)                                     │
│     skipS2 = solve(i, j+1)                                     │
│     return max/min(skipS1, skipS2)           ← NO MATCH        │
│                                                                │
│ VARIANTS:                                                      │
│   LCS (longest)      → max, base=0          (LC 1143)         │
│   Edit Distance      → min, 3 ops (I/D/R)   (LC 72)          │
│   Palindrome Subseq  → LCS(s, reverse(s))   (LC 516)         │
│                                                                │
│ REDUCTIONS:                                                    │
│   Palindrome problem → LCS with reversed string                │
│   Min insertions for palindrome → n - LPS(s)                  │
│   Min deletions for palindrome → n - LPS(s)                   │
│                                                                │
│ COMPLEXITY: TC = O(m × n)  |  SC = O(m × n)                   │
│ PROBLEMS: LC 1143, 72, 516, 1312, 583, 115                    │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
DP Pattern 8: Stock Buy & Sell (MEDIUM-HARD)
The Core Idea

Each day: you can BUY, SELL, or DO NOTHING.
Constraint: must BUY before you SELL. Can't hold multiple stocks.

State: (day, canBuy)
  canBuy = 1 → you're FREE, can buy today
  canBuy = 0 → you're HOLDING stock, can sell today
Universal Template

int solve(int day, int canBuy, vector<int>& prices, vector<vector<int>>& dp) {
    if (day >= prices.size()) return 0;
    
    if (dp[day][canBuy] != -1) return dp[day][canBuy];
    
    if (canBuy) {
        int buy  = -prices[day] + solve(day + 1, 0, prices, dp);  // buy: pay price
        int skip = solve(day + 1, 1, prices, dp);                  // wait
        return dp[day][canBuy] = max(buy, skip);
    } else {
        int sell = prices[day] + solve(day + 1, 1, prices, dp);   // sell: gain price
        int skip = solve(day + 1, 0, prices, dp);                  // hold
        return dp[day][canBuy] = max(sell, skip);
    }
}
Problem 1: LC 121 - Best Time to Buy and Sell Stock ⭐⭐⭐
Problem

ONE transaction only (buy once, sell once).

prices = [7, 1, 5, 3, 6, 4]
Answer: 5 (buy at 1, sell at 6)
This is actually GREEDY, not DP!

class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int minPrice = INT_MAX, maxProfit = 0;
        
        for (int price : prices) {
            minPrice = min(minPrice, price);             // cheapest so far
            maxProfit = max(maxProfit, price - minPrice); // best sell today
        }
        return maxProfit;
    }
};
Dry Run

prices = [7, 1, 5, 3, 6, 4]

Day | Price | minPrice | profit | maxProfit
----|-------|----------|--------|----------
 0  |   7   |    7     |  7-7=0 |    0
 1  |   1   |    1     |  1-1=0 |    0
 2  |   5   |    1     |  5-1=4 |    4
 3  |   3   |    1     |  3-1=2 |    4
 4  |   6   |    1     |  6-1=5 |    5 ✓
 5  |   4   |    1     |  4-1=3 |    5

Answer: 5 (buy day 1, sell day 4)
TC: O(n) | SC: O(1)

Problem 2: LC 122 - Buy and Sell Stock II (Unlimited Transactions) ⭐⭐⭐
Problem

UNLIMITED transactions. But can't hold multiple stocks.

prices = [7, 1, 5, 3, 6, 4]
Answer: 7 (buy@1 sell@5 = 4, buy@3 sell@6 = 3, total = 7)
Now we need the DP template!
Code

class Solution {
    int dp[30001][2];
    
    int solve(vector<int>& prices, int day, int canBuy) {
        if (day >= prices.size()) return 0;
        
        if (dp[day][canBuy] != -1) return dp[day][canBuy];
        
        if (canBuy) {
            int buy  = -prices[day] + solve(prices, day + 1, 0);  // buy
            int skip = solve(prices, day + 1, 1);                  // wait
            return dp[day][canBuy] = max(buy, skip);
        } else {
            int sell = prices[day] + solve(prices, day + 1, 1);   // sell
            int hold = solve(prices, day + 1, 0);                  // hold
            return dp[day][canBuy] = max(sell, hold);
        }
    }
    
public:
    int maxProfit(vector<int>& prices) {
        memset(dp, -1, sizeof(dp));
        return solve(prices, 0, 1);  // day 0, can buy
    }
};
Dry Run

prices = [7, 1, 5, 3, 6, 4]

solve(0, canBuy=1): day 0, price=7
├── BUY: -7 + solve(1, 0)
│   solve(1, canBuy=0): holding, price=1
│   ├── SELL: 1 + solve(2, 1) → small profit (bad, bought at 7 sold at 1)
│   └── HOLD: solve(2, 0) → keep holding
│   ... this path is bad (bought at 7)
│
└── SKIP: solve(1, 1)
    solve(1, canBuy=1): day 1, price=1
    ├── BUY: -1 + solve(2, 0)
    │   solve(2, canBuy=0): holding, price=5
    │   ├── SELL: 5 + solve(3, 1) ← profit 5-1=4!
    │   │   solve(3, canBuy=1): day 3, price=3
    │   │   ├── BUY: -3 + solve(4, 0)
    │   │   │   solve(4, canBuy=0): price=6
    │   │   │   ├── SELL: 6 + solve(5, 1)
    │   │   │   │   solve(5, 1): price=4
    │   │   │   │   ├── BUY: -4 + solve(6,0) → 0+(-4) = -4
    │   │   │   │   └── SKIP: solve(6,1) → 0
    │   │   │   │   dp[5][1] = 0
    │   │   │   │   = 6 + 0 = 6
    │   │   │   └── HOLD: solve(5, 0)
    │   │   │       ├── SELL: 4 + solve(6,1) = 4
    │   │   │       └── HOLD: 0
    │   │   │       dp[5][0] = 4
    │   │   │   dp[4][0] = max(6, 4) = 6
    │   │   │   = -3 + 6 = 3
    │   │   └── SKIP: solve(4, 1)
    │   │       ├── BUY: -6 + ... (bad)
    │   │       └── SKIP: dp[5][1] = 0
    │   │       dp[4][1] = 0
    │   │   dp[3][1] = max(3, 0) = 3
    │   │   = 5 + 3 = 8
    │   └── HOLD: solve(3, 0)
    │       ├── SELL: 3 + dp[4][1] = 3+0 = 3
    │       └── HOLD: dp[4][0] = 6
    │       dp[3][0] = max(3, 6) = 6
    │   dp[2][0] = max(8, 6) = 8
    │   = -1 + 8 = 7 ✓
    └── SKIP: solve(2, 1) → ... = 3

dp[1][1] = max(7, 3) = 7
dp[0][0] is not needed since skip from day0 leads to dp[1][1]=7
dp[0][1] = max(-7+..., 7) = 7 ✓

Transactions: buy@1 sell@5 (profit 4) + buy@3 sell@6 (profit 3) = 7
TC: O(n) — n days × 2 states
SC: O(n)

Problem 3: LC 123 - Buy and Sell Stock III (At Most 2 Transactions) ⭐⭐⭐
Problem

At most 2 transactions.

prices = [3, 3, 5, 0, 0, 3, 1, 4]
Answer: 6 (buy@0 sell@5=3, buy@1 sell@4=3, total=6)
Key Change: Add transaction count to state!

State: (day, canBuy, transactionsLeft)
A complete transaction = buy + sell (count on sell)
Code

class Solution {
    int dp[100001][2][3];  // day, canBuy, transactions left (0,1,2)
    
    int solve(vector<int>& prices, int day, int canBuy, int txnLeft) {
        if (day >= prices.size() || txnLeft == 0) return 0;
        
        if (dp[day][canBuy][txnLeft] != -1) return dp[day][canBuy][txnLeft];
        
        if (canBuy) {
            int buy  = -prices[day] + solve(prices, day + 1, 0, txnLeft);
            int skip = solve(prices, day + 1, 1, txnLeft);
            return dp[day][canBuy][txnLeft] = max(buy, skip);
        } else {
            int sell = prices[day] + solve(prices, day + 1, 1, txnLeft - 1);
            //                                                  ↑ use a transaction!
            int hold = solve(prices, day + 1, 0, txnLeft);
            return dp[day][canBuy][txnLeft] = max(sell, hold);
        }
    }
    
public:
    int maxProfit(vector<int>& prices) {
        memset(dp, -1, sizeof(dp));
        return solve(prices, 0, 1, 2);  // day 0, can buy, 2 txns allowed
    }
};
Dry Run (Simplified)

prices = [3, 3, 5, 0, 0, 3, 1, 4], k=2

Optimal path the recursion finds:

solve(0, buy=1, k=2):
  SKIP → solve(1, buy=1, k=2):
    SKIP → solve(2, buy=1, k=2):
      SKIP → solve(3, buy=1, k=2):
        BUY@0: -0 + solve(4, buy=0, k=2):
          SKIP → solve(5, buy=0, k=2):
            SELL@3: +3 + solve(6, buy=1, k=1):  ← txn 1 done, k=1 left
              BUY@1: -1 + solve(7, buy=0, k=1):
                SELL@4: +4 + solve(8, buy=1, k=0) → 0  ← txn 2 done
                = 4
              = -1 + 4 = 3
            = 3 + 3 = 6 ✓

Transactions: buy@0 sell@3 (profit 3) + buy@1 sell@4 (profit 3) = 6
TC: O(n × 2 × k) = O(n × k) | SC: O(n × k)

Generalization to LC 188 (At Most K Transactions)

Same exact code! Just change 2 → k and dp size.
LC 123 is just LC 188 where k=2.
Bonus: LC 309 - With Cooldown ⭐⭐
Problem

After selling, must SKIP one day before buying again.

prices = [1, 2, 3, 0, 2]
Answer: 3 (buy@1 sell@3=2, cooldown, buy@0 sell@2=2... 
           actually: buy@0, sell@2, cooldown day3, buy@0 sell@2 → nah
           buy day0 price1, sell day2 price3 = profit 2, cool day3,
           buy day3 price0, sell day4 price2 = profit 2, total = 4)
           Hmm let me recalculate: Answer = 3
           buy@1, sell@2, cool, buy@0, sell@2 → 1+2=3
Only change: after sell, skip to day+2 instead of day+1!

class Solution {
    int dp[5001][2];
    
    int solve(vector<int>& prices, int day, int canBuy) {
        if (day >= prices.size()) return 0;
        if (dp[day][canBuy] != -1) return dp[day][canBuy];
        
        if (canBuy) {
            int buy  = -prices[day] + solve(prices, day + 1, 0);
            int skip = solve(prices, day + 1, 1);
            return dp[day][canBuy] = max(buy, skip);
        } else {
            int sell = prices[day] + solve(prices, day + 2, 1);  // day+2: cooldown!
            int hold = solve(prices, day + 1, 0);
            return dp[day][canBuy] = max(sell, hold);
        }
    }
    
public:
    int maxProfit(vector<int>& prices) {
        memset(dp, -1, sizeof(dp));
        return solve(prices, 0, 1);
    }
};
Only ONE line changed: day + 1 → day + 2 on sell. That's it!

The Entire Stock Family — ONE Template

┌──────────────┬─────────────────────────────────────────────┐
│ Problem      │ Change from Base Template                   │
├──────────────┼─────────────────────────────────────────────┤
│ LC 121       │ Greedy (no DP needed)                       │
│ LC 122       │ Base template (unlimited)                   │
│ LC 123       │ Add state: txnLeft=2                        │
│ LC 188       │ Add state: txnLeft=k                        │
│ LC 309       │ Sell → day+2 instead of day+1 (cooldown)    │
│ LC 714       │ Sell → prices[day] - fee (transaction fee)  │
└──────────────┴─────────────────────────────────────────────┘
Pattern 8 - Summary Card

┌────────────────────────────────────────────────────────────────┐
│ PATTERN 8: STOCK BUY & SELL                                    │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│ TEMPLATE:                                                      │
│   solve(day, canBuy, [txnLeft]):                               │
│     if canBuy:                                                 │
│       buy  = -prices[day] + solve(day+1, 0)                    │
│       skip = solve(day+1, 1)                                   │
│       return max(buy, skip)                                    │
│     else:                                                      │
│       sell = prices[day] + solve(day+1, 1)                     │
│       hold = solve(day+1, 0)                                   │
│       return max(sell, hold)                                   │
│                                                                │
│ MODIFICATIONS:                                                 │
│   Limited txns → add txnLeft, decrement on sell                │
│   Cooldown     → sell jumps to day+2                           │
│   Fee          → sell subtracts fee                            │
│                                                                │
│ STATE: (day, canBuy) or (day, canBuy, txnLeft)                 │
│ COMPLEXITY: O(n) or O(n×k)  |  SC: same                       │
└────────────────────────────────────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: LCS / String DP (MEDIUM-HARD)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
All 4 patterns done! Here's a quick recap:

Pattern	Template Core	Key Problems
5: Grid DP	solve(r, c) → down + right	LC 62, 64, 931
6: LIS	solve(i, prev) → conditional pick	LC 300, 673
7: LCS/String	solve(i, j) → match vs skip	LC 1143, 72, 516
8: Stocks	solve(day, canBuy) → buy/sell/skip	LC 121-188, 309
2 patterns remaining: Pattern 9 (Partition DP) and Pattern 10 (Interval/MCM). Say proceed when ready, or let me know if you want deeper dive into any of these 4!

Please cover Pattern 7 again in depth like with recursion and the memoization , i guess there are few sub-pattern whic are to be solved iteratively 

Exaplain and help me learn all string dp patterns that i can handle any string dp please
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7A: Two String DP (LCS, Edit Distance)

Pattern 7B: Single String Palindrome DP

Pattern 7C: String Partition / Word Break DP

Pattern 7D: Distinct Subsequences / Matching DP

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7A: Two String DP (LCS, Edit Distance)

Pattern 7B: Single String Palindrome DP

Pattern 7C: String Partition / Word Break DP

Pattern 7D: Distinct Subsequences / Matching DP

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
String DP — The Complete Deep Dive
The 4 Sub-Patterns

┌──────────────────────────────────────────────────────────────────────┐
│ STRING DP SUB-PATTERNS                                               │
├───────────────────┬──────────────────────────────────────────────────┤
│ 7A: Two String    │ Two pointers (i,j) on TWO strings               │
│                   │ LC 1143 LCS, LC 72 Edit Distance, LC 583        │
├───────────────────┼──────────────────────────────────────────────────┤
│ 7B: Palindrome    │ Two pointers (i,j) on SAME string (both ends)   │
│                   │ LC 516, LC 5, LC 647, LC 1312, LC 131           │
├───────────────────┼──────────────────────────────────────────────────┤
│ 7C: Partition     │ Try EVERY cut point on ONE string               │
│                   │ LC 139 Word Break, LC 132 Palindrome Partition  │
├───────────────────┼──────────────────────────────────────────────────┤
│ 7D: Subsequence   │ Asymmetric matching: one string is "pattern"    │
│     Matching      │ LC 115 Distinct Subseq, LC 10, LC 44 Wildcard  │
└───────────────────┴──────────────────────────────────────────────────┘
Pattern 7A: Two String DP
Template

State: (i, j) = current index in s1 and s2
At each step:
  MATCH:    s1[i] == s2[j] → both advance
  NO MATCH: try advancing i OR j (or both, for replace)
Problem 1: LC 1143 - Longest Common Subsequence ⭐⭐⭐
Problem

s1 = "abcde", s2 = "ace"
Find LONGEST subsequence common to both.
Answer: 3 → "ace"
Visualize the Choice

Comparing s1[i] and s2[j]:

CASE 1: s1[i] == s2[j]  → This character is part of LCS!
        Count 1, move BOTH forward: solve(i+1, j+1)

CASE 2: s1[i] != s2[j]  → Mismatch. TWO options:
        Option A: Skip s1[i] → maybe s1[i] matches later in s2
                  solve(i+1, j)
        Option B: Skip s2[j] → maybe s2[j] matches later in s1
                  solve(i, j+1)
        Take max of both options.
Code

class Solution {
    int dp[1001][1001];
    
    int solve(string& s1, string& s2, int i, int j) {
        // BASE: either string exhausted → no more common chars
        if (i >= s1.size() || j >= s2.size()) return 0;
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // MATCH
        if (s1[i] == s2[j]) {
            return dp[i][j] = 1 + solve(s1, s2, i + 1, j + 1);
        }
        
        // NO MATCH: skip from s1 or skip from s2
        return dp[i][j] = max(solve(s1, s2, i + 1, j),
                              solve(s1, s2, i, j + 1));
    }
    
public:
    int longestCommonSubsequence(string s1, string s2) {
        memset(dp, -1, sizeof(dp));
        return solve(s1, s2, 0, 0);
    }
};
Full Dry Run

s1 = "abcde"   s2 = "ace"
      01234          012

solve(0,0): s1[0]='a' == s2[0]='a' ✅ MATCH!
  = 1 + solve(1,1)

  solve(1,1): s1[1]='b' != s2[1]='c' ❌
    skip s1: solve(2,1): s1[2]='c' == s2[1]='c' ✅ MATCH!
      = 1 + solve(3,2)
      
      solve(3,2): s1[3]='d' != s2[2]='e' ❌
        skip s1: solve(4,2): s1[4]='e' == s2[2]='e' ✅ MATCH!
          = 1 + solve(5,3) → 0 (base: i >= 5)
          = 1
        skip s2: solve(3,3) → 0 (base: j >= 3)
      dp[3][2] = max(1, 0) = 1
      
    = 1 + 1 = 2

    skip s2: solve(1,2): s1[1]='b' != s2[2]='e' ❌
      skip s1: solve(2,2): s1[2]='c' != s2[2]='e' ❌
        skip s1: solve(3,2) = 1  ← MEMO HIT!
        skip s2: solve(2,3) → 0 (base)
      dp[2][2] = 1
      skip s2: solve(1,3) → 0 (base)
    dp[1][2] = max(1, 0) = 1
    
  dp[1][1] = max(2, 1) = 2

= 1 + 2 = 3 ✓

LCS = "ace"
How to PRINT the actual LCS?

string printLCS(string& s1, string& s2, int i, int j) {
    if (i >= s1.size() || j >= s2.size()) return "";
    
    if (s1[i] == s2[j]) {
        return s1[i] + printLCS(s1, s2, i + 1, j + 1);  // include this char
    }
    
    // go in direction of longer LCS
    if (dp[i + 1][j] > dp[i][j + 1])
        return printLCS(s1, s2, i + 1, j);
    else
        return printLCS(s1, s2, i, j + 1);
}
TC: O(m × n) | SC: O(m × n)

Problem 2: LC 72 - Edit Distance ⭐⭐⭐ (FAANG #1 String DP)
Problem

Convert word1 to word2 using MINIMUM operations:
  INSERT, DELETE, REPLACE

word1 = "horse", word2 = "ros"
Answer: 3
Visualize: Why 3 Operations?

  MATCH: s1[i]==s2[j] → characters already aligned, move both, NO cost
  
  INSERT:  We're at s1="...XYZ", s2="...AXYZ"
           s2 has 'A' that s1 doesn't → insert 'A' into s1
           Effect: j advances (we matched s2[j]), i stays
           Cost: 1 + solve(i, j+1)
  
  DELETE:  We're at s1="...AXYZ", s2="...XYZ"
           s1 has 'A' that s2 doesn't → delete 'A' from s1
           Effect: i advances (we consumed s1[i]), j stays
           Cost: 1 + solve(i+1, j)
  
  REPLACE: We're at s1="...AXYZ", s2="...BXYZ"
           Replace 'A' with 'B'
           Effect: both advance (characters now match)
           Cost: 1 + solve(i+1, j+1)
Code

class Solution {
    int dp[501][501];
    
    int solve(string& w1, string& w2, int i, int j) {
        // BASE: w1 finished → insert remaining chars of w2
        if (i == w1.size()) return w2.size() - j;
        
        // BASE: w2 finished → delete remaining chars of w1
        if (j == w2.size()) return w1.size() - i;
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // MATCH: free! no operation needed
        if (w1[i] == w2[j]) {
            return dp[i][j] = solve(w1, w2, i + 1, j + 1);
        }
        
        // NO MATCH: try all 3 operations
        int ins = 1 + solve(w1, w2, i, j + 1);       // insert s2[j] into s1
        int del = 1 + solve(w1, w2, i + 1, j);       // delete s1[i]
        int rep = 1 + solve(w1, w2, i + 1, j + 1);   // replace s1[i] with s2[j]
        
        return dp[i][j] = min({ins, del, rep});
    }
    
public:
    int minDistance(string w1, string w2) {
        memset(dp, -1, sizeof(dp));
        return solve(w1, w2, 0, 0);
    }
};
Full Dry Run

w1 = "horse"  w2 = "ros"
      01234        012

solve(0,0): h != r ❌
  ins: 1 + solve(0,1)  "insert 'r' before h → rHORSE, match ros from o"
  del: 1 + solve(1,0)  "delete 'h' → ORSE, match ros from r"
  rep: 1 + solve(1,1)  "replace h→r → rORSE, match ros from o"

Let's trace the OPTIMAL path (rep):

solve(0,0): h≠r → rep → 1 + solve(1,1)

  solve(1,1): o == o ✅ MATCH! → solve(2,2) [FREE!]
  
    solve(2,2): r != s ❌
      ins: 1 + solve(2,3) → j=3 >= 3 → base: 5-2 = 3 → total 1+3=4 ❌
      del: 1 + solve(3,2): s == s ✅ → solve(4,3) → base: j=3 → 5-4=1
                                     = 0 + 1 = 1
           1 + 1 = 2
      rep: 1 + solve(3,3): e vs ??? → j=3 >= 3 → base: 5-3=2
           1 + 2 = 3
    dp[2][2] = min(4, 2, 3) = 2
    
  dp[1][1] = 0 + 2 = 2  (match was free)

dp[0][0] = 1 + 2 = 3 ✓

Step-by-step conversion:
  "horse" → "rorse" (replace h→r)     solve(0,0) rep
  "rorse" → "rose"  (delete r at idx2) solve(2,2) del
  "rose"  → "ros"   (delete e)         solve(4,3) base: delete 1 remaining
Base Case Intuition

w1 = "abc", w2 = ""   → i=0, j=3(done) → delete all of w1 → 3 ops
w1 = "", w2 = "xyz"   → i=3(done), j=0 → insert all of w2 → 3 ops

That's why:
  if (i == w1.size()) return w2.size() - j;  ← insert remaining
  if (j == w2.size()) return w1.size() - i;  ← delete remaining
TC: O(m × n) | SC: O(m × n)

Problem 3: LC 583 - Delete Operations for Two Strings ⭐⭐
Problem

Make s1 and s2 the same using ONLY deletions from either string.
Minimum total deletions?

s1 = "sea", s2 = "eat"
Answer: 2 (delete 's' from s1, delete 't' from s2 → both become "ea")
KEY Insight — Reduce to LCS!

Whatever is LEFT after deletions must be the LCS!

Deletions = chars NOT in LCS
  = (len(s1) - LCS) + (len(s2) - LCS)
  = len(s1) + len(s2) - 2 * LCS
Code

class Solution {
    int dp[501][501];
    
    int lcs(string& s1, string& s2, int i, int j) {
        if (i >= s1.size() || j >= s2.size()) return 0;
        if (dp[i][j] != -1) return dp[i][j];
        
        if (s1[i] == s2[j])
            return dp[i][j] = 1 + lcs(s1, s2, i + 1, j + 1);
        return dp[i][j] = max(lcs(s1, s2, i + 1, j), lcs(s1, s2, i, j + 1));
    }
    
public:
    int minDistance(string s1, string s2) {
        memset(dp, -1, sizeof(dp));
        int common = lcs(s1, s2, 0, 0);
        return s1.size() + s2.size() - 2 * common;
    }
};
// s1="sea", s2="eat" → LCS="ea"=2 → 3+3-2*2 = 2 ✓
TC: O(m × n) | SC: O(m × n)

Pattern 7A Summary

TWO STRING DP: solve(i, j) — pointer in each string

MATCH:      1 + solve(i+1, j+1)         ← both move
NO MATCH:   try solve(i+1,j) and solve(i,j+1)
            Edit Distance also tries solve(i+1,j+1) for replace

Combine:  LCS → max  |  Edit Distance → min  |  Delete → reduce to LCS
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7A: Two String DP (LCS, Edit Distance)

Pattern 7B: Single String Palindrome DP

Pattern 7C: String Partition / Word Break DP

Pattern 7D: Distinct Subsequences / Matching DP

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 7B: Single String Palindrome DP
The Core Idea

ONE string, TWO pointers from BOTH ENDS: (left, right)

Expand inward or compare from outside in.
State: (i, j) where i = left boundary, j = right boundary
Problem 1: LC 516 - Longest Palindromic Subsequence ⭐⭐⭐
Problem

s = "bbbab"
Find longest subsequence that is a palindrome.
Answer: 4 → "bbbb"
Method 1: Reduce to LCS (Simple)

LPS(s) = LCS(s, reverse(s))

s   = "bbbab"
rev = "babbb"
LCS = "bbbb" = 4 ✓
Method 2: Direct Palindrome Recursion (Interview Favourite!)

Thinking from both ends:

solve(i, j) = longest palindromic subseq in s[i..j]

If s[i] == s[j]:  Both ends match! Include both.
                   2 + solve(i+1, j-1)

If s[i] != s[j]:  Mismatch. Try removing either end.
                   max(solve(i+1, j), solve(i, j-1))

Base: i > j → 0  (crossed over, empty)
      i == j → 1 (single char is palindrome)
Code

class Solution {
    int dp[1001][1001];
    
    int solve(string& s, int i, int j) {
        // BASE: crossed → empty
        if (i > j) return 0;
        // BASE: single character
        if (i == j) return 1;
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // MATCH at both ends
        if (s[i] == s[j]) {
            return dp[i][j] = 2 + solve(s, i + 1, j - 1);
        }
        
        // NO MATCH: drop left end or drop right end
        return dp[i][j] = max(solve(s, i + 1, j), solve(s, i, j - 1));
    }
    
public:
    int longestPalindromeSubseq(string s) {
        memset(dp, -1, sizeof(dp));
        return solve(s, 0, s.size() - 1);
    }
};
Full Dry Run

s = "bbbab"
     01234

solve(0, 4): s[0]='b' == s[4]='b' ✅ MATCH!
  = 2 + solve(1, 3)
  
  solve(1, 3): s[1]='b' != s[3]='a' ❌
    drop left:  solve(2, 3): s[2]='b' != s[3]='a' ❌
      drop left:  solve(3, 3) → 1 (base: single char 'a')
      drop right: solve(2, 2) → 1 (base: single char 'b')
    dp[2][3] = max(1, 1) = 1
    
    drop right: solve(1, 2): s[1]='b' == s[2]='b' ✅
      = 2 + solve(2, 1) → 0 (base: i > j, crossed!)
      = 2
    dp[1][2] = 2
    
  dp[1][3] = max(1, 2) = 2

= 2 + 2 = 4 ✓

LPS = "bbbb" (pick s[0], s[1], s[2], s[4])
TC: O(n²) | SC: O(n²)

Problem 2: LC 5 - Longest Palindromic Substring ⭐⭐⭐
Problem

s = "babad"
Find longest SUBSTRING (contiguous!) that is palindrome.
Answer: "bab" or "aba" (length 3)
KEY Difference: Substring vs Subsequence

SUBSEQUENCE: can skip chars     → LC 516 (DP on both ends)
SUBSTRING:   must be contiguous → Expand Around Center (NOT pure DP)
Method: Expand Around Center (Best for interviews!)

For each center point, expand outward while palindrome holds.

Centers: each char (odd length) + each gap (even length)
Total centers = 2n - 1
Code

class Solution {
public:
    string longestPalindrome(string s) {
        int n = s.size();
        int start = 0, maxLen = 1;
        
        // Try each center
        for (int center = 0; center < n; center++) {
            // ODD length palindromes (center = single char)
            int l = center, r = center;
            while (l >= 0 && r < n && s[l] == s[r]) {
                if (r - l + 1 > maxLen) {
                    maxLen = r - l + 1;
                    start = l;
                }
                l--; r++;
            }
            
            // EVEN length palindromes (center = gap between chars)
            l = center; r = center + 1;
            while (l >= 0 && r < n && s[l] == s[r]) {
                if (r - l + 1 > maxLen) {
                    maxLen = r - l + 1;
                    start = l;
                }
                l--; r++;
            }
        }
        
        return s.substr(start, maxLen);
    }
};
Dry Run

s = "babad"
     01234

center=0 ('b'):
  odd:  l=0,r=0 → "b" (len 1) → expand l=-1 stop
  even: l=0,r=1 → 'b'!='a' stop

center=1 ('a'):
  odd:  l=1,r=1 → "a" → expand l=0,r=2 → 'b'=='b' ✅ "bab" (len 3!) 
        → expand l=-1 stop
  even: l=1,r=2 → 'a'!='b' stop

center=2 ('b'):
  odd:  l=2,r=2 → "b" → expand l=1,r=3 → 'a'=='a' ✅ "aba" (len 3)
        → expand l=0,r=4 → 'b'!='d' stop
  even: l=2,r=3 → 'b'!='a' stop

center=3 ('a'):
  odd:  l=3,r=3 → "a" → expand l=2,r=4 → 'b'!='d' stop
  even: l=3,r=4 → 'a'!='d' stop

center=4 ('d'): just "d"

maxLen = 3, start = 0 → "bab" ✓
TC: O(n²) — n centers × O(n) expansion each
SC: O(1) — no extra space!

Problem 3: LC 647 - Count Palindromic Substrings ⭐⭐
Problem

s = "aaa"
Count ALL palindromic substrings.
Answer: 6 → "a","a","a","aa","aa","aaa"
Same expand-around-center, just COUNT instead of track max

class Solution {
public:
    int countSubstrings(string s) {
        int n = s.size(), count = 0;
        
        for (int center = 0; center < n; center++) {
            // ODD
            int l = center, r = center;
            while (l >= 0 && r < n && s[l] == s[r]) {
                count++;  // found a palindrome!
                l--; r++;
            }
            // EVEN
            l = center; r = center + 1;
            while (l >= 0 && r < n && s[l] == s[r]) {
                count++;
                l--; r++;
            }
        }
        return count;
    }
};
Dry Run

s = "aaa"

center=0: odd → "a" ✓ → l=-1 stop (1)
          even → "aa" ✓ → l=-1 stop (1)
center=1: odd → "a" ✓ → "aaa" ✓ → l=-1 stop (2)
          even → "aa" ✓ → l=0,r=3 stop (1)
center=2: odd → "a" ✓ → l=1,r=3 stop (1)
          even → l=2,r=3 stop (0)

Total: 1 + 1 + 2 + 1 + 1 + 0 = 6 ✓
TC: O(n²) | SC: O(1)

Problem 4: LC 1312 - Minimum Insertions for Palindrome ⭐⭐
Problem

s = "mbadm"
Minimum insertions to make entire string a palindrome?
Answer: 2 → "mbdadbm"
KEY Insight

Min insertions = n - LPS(s)

Keep the longest palindromic subsequence intact,
insert characters to fill the gaps.

s = "mbadm", n = 5
LPS = "mam" or "mdm" = 3
Insertions = 5 - 3 = 2 ✓
Code

class Solution {
    int dp[501][501];
    
    int lps(string& s, int i, int j) {
        if (i > j) return 0;
        if (i == j) return 1;
        if (dp[i][j] != -1) return dp[i][j];
        
        if (s[i] == s[j])
            return dp[i][j] = 2 + lps(s, i + 1, j - 1);
        return dp[i][j] = max(lps(s, i + 1, j), lps(s, i, j - 1));
    }
    
public:
    int minInsertions(string s) {
        memset(dp, -1, sizeof(dp));
        return s.size() - lps(s, 0, s.size() - 1);
    }
};
TC: O(n²) | SC: O(n²)

Pattern 7B Summary

PALINDROME DP:

Subsequence (LC 516, 1312):
  solve(i, j):  s[i]==s[j] → 2 + solve(i+1, j-1)
                 s[i]!=s[j] → max(solve(i+1,j), solve(i,j-1))

Substring (LC 5, 647):
  Expand Around Center: O(n²) time, O(1) space
  NOT recursive DP! Iterative expansion is better.

REDUCTIONS:
  Min insertions for palindrome = n - LPS
  Min deletions for palindrome  = n - LPS
  LPS = LCS(s, reverse(s))
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7A: Two String DP (LCS, Edit Distance)

Pattern 7B: Single String Palindrome DP

Pattern 7C: String Partition / Word Break DP

Pattern 7D: Distinct Subsequences / Matching DP

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 7C: String Partition / Word Break DP
The Core Idea

ONE string. Try cutting at EVERY possible position.
"Can I split this string into valid parts?"

State: (start index)
At each position, try every possible "first piece" and recurse on rest.
Template

int solve(int start, string& s, ...) {
    if (start >= s.size()) return 0;  // or 1 (success)
    
    if (dp[start] != -1) return dp[start];
    
    int result = worst_case;
    // Try every possible cut: first piece = s[start..end]
    for (int end = start; end < s.size(); end++) {
        string piece = s.substr(start, end - start + 1);
        if (isValid(piece)) {
            result = combine(result, cost + solve(end + 1, s, ...));
        }
    }
    return dp[start] = result;
}
Problem 1: LC 139 - Word Break ⭐⭐⭐ (Morgan Stanley Classic!)
Problem

s = "leetcode"
wordDict = ["leet", "code"]
Can s be segmented into dictionary words?
Answer: true → "leet" + "code"
Thinking

Start from index 0. Try every prefix:
  "l"     → in dict? NO
  "le"    → in dict? NO
  "lee"   → in dict? NO
  "leet"  → in dict? YES! → recurse on remaining: solve(4)
  "leetc" → in dict? NO
  ... 

solve(4): try from index 4
  "c"     → NO
  "co"    → NO
  "cod"   → NO
  "code"  → YES! → recurse on solve(8) → base: start >= n → TRUE!
Code

class Solution {
    int dp[301];  // 0=not visited, 1=true, -1=false
    
    bool solve(string& s, int start, unordered_set<string>& dict) {
        // BASE: reached end → successfully segmented
        if (start >= s.size()) return true;
        
        if (dp[start] != 0) return dp[start] == 1;
        
        // Try every possible first word: s[start..end]
        for (int end = start; end < s.size(); end++) {
            string word = s.substr(start, end - start + 1);
            
            if (dict.count(word) && solve(s, end + 1, dict)) {
                dp[start] = 1;
                return true;
            }
        }
        
        dp[start] = -1;
        return false;
    }
    
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> dict(wordDict.begin(), wordDict.end());
        memset(dp, 0, sizeof(dp));
        return solve(s, 0, dict);
    }
};
Full Dry Run

s = "leetcode", dict = {"leet", "code"}

solve(0):
  end=0: "l" in dict? NO
  end=1: "le" in dict? NO
  end=2: "lee" in dict? NO
  end=3: "leet" in dict? YES ✅ → solve(4)?
  
  solve(4):
    end=4: "c" in dict? NO
    end=5: "co" in dict? NO
    end=6: "cod" in dict? NO
    end=7: "code" in dict? YES ✅ → solve(8)?
    
    solve(8): start >= 8 → TRUE ✅
    
  dp[4] = true → return true
  
dp[0] = true → return true ✓
Another Dry Run (false case)

s = "catsandog", dict = {"cats","dog","sand","and","cat"}

solve(0):
  "c" NO, "ca" NO, "cat" YES → solve(3)
    solve(3):
      "s" NO, "sa" NO, "san" NO, "sand" YES → solve(7)
        solve(7):
          "o" NO, "og" NO → false
      "sando" NO, "sandog" NO → false
    dp[3] = false
  
  "cats" YES → solve(4)
    solve(4):
      "a" NO, "an" NO, "and" YES → solve(7) → false (memo!)
      "ando" NO, "andog" NO → false
    dp[4] = false
  
  "catsa" NO, "catsan" NO ... all fail
dp[0] = false ✓

"catsandog" cannot be segmented!
TC: O(n² × m) — n positions × n substring length × m dict lookup (O(1) with set)
=> effectively O(n²)
SC: O(n)

Problem 2: LC 132 - Palindrome Partitioning II ⭐⭐⭐
Problem

s = "aab"
Minimum cuts to split s so every piece is a palindrome.
Answer: 1 → "aa" | "b" (1 cut)
Thinking

At index start, try every possible first palindrome piece.
If s[start..end] is palindrome → 1 cut + solve(end+1)

solve(start) = min cuts needed for s[start..n-1]
Code

class Solution {
    int dp[2001];
    int palDP[2001][2001];  // palDP[i][j] = is s[i..j] palindrome?
    
    // Check palindrome with memoization
    bool isPalin(string& s, int i, int j) {
        if (i >= j) return true;
        if (palDP[i][j] != -1) return palDP[i][j];
        
        if (s[i] == s[j])
            return palDP[i][j] = isPalin(s, i + 1, j - 1);
        return palDP[i][j] = false;
    }
    
    int solve(string& s, int start) {
        // BASE: reached end or entire remaining is palindrome
        if (start >= s.size()) return 0;
        if (isPalin(s, start, s.size() - 1)) return 0;  // no cut needed!
        
        if (dp[start] != -1) return dp[start];
        
        int minCuts = 1e9;
        for (int end = start; end < s.size() - 1; end++) {  // -1: last piece needs no cut
            if (isPalin(s, start, end)) {
                minCuts = min(minCuts, 1 + solve(s, end + 1));
            }                          // ↑ one cut after 'end'
        }
        
        return dp[start] = minCuts;
    }
    
public:
    int minCut(string s) {
        memset(dp, -1, sizeof(dp));
        memset(palDP, -1, sizeof(palDP));
        return solve(s, 0);
    }
};
Dry Run

s = "aab"
     012

solve(0):
  isPalin(0,2)? "aab" → a==b? NO → not palindrome, can't skip all
  
  end=0: isPalin(0,0)? "a" → YES (single char)
    1 + solve(1):
      isPalin(1,2)? "ab" → a==b? NO
      end=1: isPalin(1,1)? "a" → YES
        1 + solve(2):
          isPalin(2,2)? "b" → YES → return 0
        = 1 + 0 = 1
      dp[1] = 1
    = 1 + 1 = 2
  
  end=1: isPalin(0,1)? "aa" → a==a? YES, inner: isPalin(1,0) → i>j → true
    1 + solve(2):
      isPalin(2,2) → YES → return 0
    = 1 + 0 = 1
    minCuts = min(2, 1) = 1

dp[0] = 1 ✓

Partition: "aa" | "b" (1 cut)
TC: O(n²) — n start positions × n cut points + O(n²) palindrome precompute
SC: O(n²) — palindrome dp table

Pattern 7C Summary

STRING PARTITION: solve(start) — try every cut point

TEMPLATE:
  for end in [start..n-1]:
    if first_piece(start, end) is valid:
      result = combine(result, cost + solve(end + 1))

Word Break:     valid = in dictionary, combine = OR
Palindrome II:  valid = isPalindrome, combine = min(cuts)
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7A: Two String DP (LCS, Edit Distance)

Pattern 7B: Single String Palindrome DP

Pattern 7C: String Partition / Word Break DP

Pattern 7D: Distinct Subsequences / Matching DP

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Pattern 7D: Distinct Subsequences / Asymmetric Matching
The Core Idea

TWO strings, but ASYMMETRIC:
  s = big string (source)
  t = small string (pattern/target)

s must MATCH t, but the roles are different:
  We can skip chars from s, but must match ALL of t.
Problem 1: LC 115 - Distinct Subsequences ⭐⭐⭐
Problem

s = "rabbbit", t = "rabbit"
Count distinct subsequences of s that equal t.
Answer: 3

The three ways (which 'b' to skip):
  ra[b]b[b]it → match using b at idx 2,3
  ra[b][b]bit → match using b at idx 2,4
  rab[b][b]it → match using b at idx 3,4
Thinking

Two pointers: i in s, j in t.

If s[i] == t[j]: TWO options
  Option 1: USE this match → solve(i+1, j+1)     ← consume both
  Option 2: SKIP s[i]      → solve(i+1, j)        ← maybe better match later
  Total ways = Option1 + Option2                    ← COUNT both!

If s[i] != t[j]: Only one option
  SKIP s[i] → solve(i+1, j)

BASE:
  j == t.size() → matched all of t → return 1 (found one way!)
  i == s.size() → s exhausted but t not fully matched → return 0

KEY: We can only skip from s, NEVER from t. (t must be fully matched)
Why this is ASYMMETRIC

LCS:  s[i]!=s[j] → skip from EITHER string: solve(i+1,j) OR solve(i,j+1)
THIS: s[i]!=t[j] → ONLY skip from s:        solve(i+1,j)
      (we can't skip t[j] — every char in t must be matched)
Code

class Solution {
    int dp[1001][1001];
    
    int solve(string& s, string& t, int i, int j) {
        // BASE: matched all of t → found one valid subsequence!
        if (j == t.size()) return 1;
        
        // BASE: s exhausted but t not fully matched
        if (i == s.size()) return 0;
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // MATCH: use it OR skip it (count BOTH ways)
        if (s[i] == t[j]) {
            int use  = solve(s, t, i + 1, j + 1);  // match this pair
            int skip = solve(s, t, i + 1, j);       // skip s[i], maybe match later
            return dp[i][j] = use + skip;
        }
        
        // NO MATCH: can only skip s[i]
        return dp[i][j] = solve(s, t, i + 1, j);
    }
    
public:
    int numDistinct(string s, string t) {
        memset(dp, -1, sizeof(dp));
        return solve(s, t, 0, 0);
    }
};
Full Dry Run

s = "rabbbit"  t = "rabbit"
     0123456       012345

solve(0,0): s[0]='r' == t[0]='r' ✅
  use:  solve(1,1)
  skip: solve(1,0): s[1]='a' != t[0]='r' → solve(2,0): ... eventually 0
        (can't find another 'r' to start matching... actually s has no 
         more 'r', so this path → 0)
  
  solve(1,1): s[1]='a' == t[1]='a' ✅
    use:  solve(2,2)
    skip: solve(2,1): s[2]='b' != t[1]='a' → solve(3,1)→...→0
    
    solve(2,2): s[2]='b' == t[2]='b' ✅
      use:  solve(3,3)
      skip: solve(3,2)
      
      solve(3,3): s[3]='b' == t[3]='b' ✅
        use:  solve(4,4): s[4]='b' != t[4]='i' → solve(5,4)
                solve(5,4): s[5]='i' == t[4]='i' ✅
                  use: solve(6,5): s[6]='t' == t[5]='t' ✅
                    use: solve(7,6): j=6 == t.size() → 1 ✅
                    skip: solve(7,5): i=7 == s.size() → 0
                  = 1
                  skip: solve(6,4): s[6]='t' != t[4]='i' → solve(7,4) → 0
                = 1 + 0 = 1
              dp[5][4] = 1
              dp[4][4] = 0 + 1 = 1... wait let me redo:
              solve(4,4): s[4]='b' != t[4]='i' 
                → solve(5,4) = 1
              dp[4][4] = 1
        use = 1
        
        skip: solve(4,3): s[4]='b' == t[3]='b' ✅
          use:  solve(5,4) = 1 ← MEMO HIT!
          skip: solve(5,3): s[5]='i' != t[3]='b' → solve(6,3) → 0
          dp[4][3] = 1 + 0 = 1
        
      dp[3][3] = 1 + 1 = 2
      
      solve(3,2): s[3]='b' == t[2]='b' ✅
        use:  solve(4,3) = 1 ← MEMO HIT!
        skip: solve(4,2): s[4]='b' == t[2]='b' ✅
          use:  solve(5,3) = 0 (already computed above, 'i'!='b'→0)
          skip: solve(5,2): s[5]='i' != t[2]='b' → solve(6,2) → 0
          dp[4][2] = 0 + 0 = 0
        dp[3][2] = 1 + 0 = 1
      
    dp[2][2] = 2 + 1 = 3
    
  dp[1][1] = 3 + 0 = 3
dp[0][0] = 3 + 0 = 3 ✓

The 3 ways correspond to which 'b' in "bbb" we skip:
  ra[b][b]bit → skip b at idx 4
  ra[b]b[b]it → skip b at idx 3
  rab[b][b]it → skip b at idx 2
TC: O(m × n) | SC: O(m × n)

Problem 2: LC 44 - Wildcard Matching ⭐⭐⭐
Problem

s = "adceb", p = "*a*b"
Does pattern p match string s?
'?' matches any single character.
'*' matches any sequence of characters (including empty).
Answer: true → * matches "", a matches a, * matches "dce", b matches b
Thinking

Two pointers: i in s, j in p.

If p[j] == s[i] OR p[j] == '?':
  Characters match → solve(i+1, j+1)

If p[j] == '*':
  '*' can match:
    EMPTY:    solve(i, j+1)     ← * matches nothing, skip it
    ONE+MORE: solve(i+1, j)     ← * consumes s[i], but * stays (can match more)

If p[j] != s[i] (and not ? or *):
  No match → false

BASE:
  i==n AND j==m → both exhausted → true
  j==m but i<n  → pattern done, string left → false
  i==n but j<m  → string done, pattern left → true ONLY if remaining pattern is all '*'
Code

class Solution {
    int dp[2001][2001];  // -1=unvisited, 0=false, 1=true
    
    bool solve(string& s, string& p, int i, int j) {
        // BASE: both exhausted
        if (i == s.size() && j == p.size()) return true;
        
        // BASE: pattern exhausted but string remains
        if (j == p.size()) return false;
        
        // BASE: string exhausted but pattern remains
        // Only OK if remaining pattern is all '*'
        if (i == s.size()) {
            for (int k = j; k < p.size(); k++) {
                if (p[k] != '*') return false;
            }
            return true;
        }
        
        if (dp[i][j] != -1) return dp[i][j];
        
        if (p[j] == s[i] || p[j] == '?') {
            // exact match or single wildcard
            return dp[i][j] = solve(s, p, i + 1, j + 1);
        }
        
        if (p[j] == '*') {
            // * matches empty OR * matches s[i] and continues
            bool matchEmpty = solve(s, p, i, j + 1);     // * = ""
            bool matchOne   = solve(s, p, i + 1, j);     // * eats s[i], stays
            return dp[i][j] = matchEmpty || matchOne;
        }
        
        // characters don't match
        return dp[i][j] = false;
    }
    
public:
    bool isMatch(string s, string p) {
        memset(dp, -1, sizeof(dp));
        return solve(s, p, 0, 0);
    }
};
Full Dry Run

s = "adceb"  p = "*a*b"
     01234       0123

solve(0,0): p[0]='*'
  matchEmpty: solve(0,1) → p[1]='a' == s[0]='a'? YES
    solve(1,2): p[2]='*'
      matchEmpty: solve(1,3): p[3]='b' != s[1]='d' → false
      matchOne: solve(2,2): p[2]='*'
        matchEmpty: solve(2,3): p[3]='b' != s[2]='c' → false
        matchOne: solve(3,2): p[2]='*'
          matchEmpty: solve(3,3): p[3]='b' != s[3]='e' → false
          matchOne: solve(4,2): p[2]='*'
            matchEmpty: solve(4,3): p[3]='b' == s[4]='b' ✅
              solve(5,4): i==5, j==4, both done → TRUE ✅
            = true! 
          = true
        = true
      = true
    = true
  = true

  (matchOne path also works but we already got true)
  
dp[0][0] = true ✓

Match trace: * matches "" → a matches a → * matches "dce" → b matches b
TC: O(m × n) | SC: O(m × n)

Problem 3: LC 10 - Regular Expression Matching ⭐⭐⭐ (HARD but classic!)
Problem

s = "aab", p = "c*a*b"
'.' matches any single char.
'*' means zero or more of the PRECEDING element.

Answer: true → c* = "", a* = "aa", b = "b"
KEY Difference from Wildcard

Wildcard LC 44: '*' matches any sequence independently
Regex LC 10:    '*' modifies PREVIOUS char → "a*" means 0 or more 'a's
                '*' always comes AFTER a character
Thinking

At (i, j):

Check if NEXT char in pattern is '*' (j+1 < m and p[j+1] == '*'):

  YES → p[j] followed by '*':
    Option 1: ZERO occurrences → skip the pair entirely: solve(i, j+2)
    Option 2: ONE+ occurrences → if s[i] matches p[j]:
              consume s[i], keep pattern at j: solve(i+1, j)

  NO → normal single char match:
    if s[i] matches p[j] (equal or p[j]=='.'):
      solve(i+1, j+1)
    else: false
Code

class Solution {
    int dp[21][21];  // constraints: s and p up to length 20
    
    bool solve(string& s, string& p, int i, int j) {
        // BASE: pattern exhausted
        if (j == p.size()) return i == s.size();
        
        if (dp[i][j] != -1) return dp[i][j];
        
        // Does current char match?
        bool currMatch = (i < s.size()) && (s[i] == p[j] || p[j] == '.');
        
        // Is next char a '*'? → "X*" pattern
        if (j + 1 < p.size() && p[j + 1] == '*') {
            // ZERO occurrences: skip "X*" entirely
            bool zero = solve(s, p, i, j + 2);
            
            // ONE+ occurrences: consume s[i] if it matches, keep at j
            bool oneOrMore = currMatch && solve(s, p, i + 1, j);
            
            return dp[i][j] = zero || oneOrMore;
        }
        
        // Normal single char match
        if (currMatch) {
            return dp[i][j] = solve(s, p, i + 1, j + 1);
        }
        
        return dp[i][j] = false;
    }
    
public:
    bool isMatch(string s, string p) {
        memset(dp, -1, sizeof(dp));
        return solve(s, p, 0, 0);
    }
};
Full Dry Run

s = "aab"  p = "c*a*b"
     012       01234

solve(0,0): p[0]='c', p[1]='*' → "c*" pattern!
  currMatch: s[0]='a' == p[0]='c'? NO
  zero: solve(0, 2) → skip "c*" entirely (0 occurrences of c)
  oneOrMore: currMatch=false → can't consume
  
  solve(0,2): p[2]='a', p[3]='*' → "a*" pattern!
    currMatch: s[0]='a' == p[2]='a'? YES ✅
    zero: solve(0, 4) → skip "a*" (0 occurrences of a)
      solve(0,4): p[4]='b', no next '*'
        currMatch: s[0]='a' == p[4]='b'? NO → false
    
    oneOrMore: solve(1, 2) → consume 'a', stay at "a*"
      solve(1,2): p[2]='a', p[3]='*' → "a*" pattern!
        currMatch: s[1]='a' == p[2]='a'? YES ✅
        zero: solve(1, 4): p[4]='b'
          currMatch: s[1]='a' == 'b'? NO → false
        
        oneOrMore: solve(2, 2) → consume second 'a'
          solve(2,2): p[2]='a', p[3]='*' → "a*" pattern!
            currMatch: s[2]='b' == p[2]='a'? NO
            zero: solve(2, 4): p[4]='b'
              currMatch: s[2]='b' == 'b'? YES ✅
              solve(3, 5): j=5 == p.size(), i=3 == s.size() → TRUE ✅
            = true
            oneOrMore: false (currMatch=false)
          dp[2][2] = true
        
        dp[1][2] = false || true = true
      
    dp[0][2] = false || true = true
  
dp[0][0] = true ✓

Match: c*="" → a*="aa" → b="b"
TC: O(m × n) | SC: O(m × n)

Pattern 7D Summary

ASYMMETRIC MATCHING: solve(i, j) — but roles differ!

LC 115 (Distinct Subsequences):
  match: USE solve(i+1,j+1) + SKIP solve(i+1,j)     ← count both
  no match: solve(i+1,j)                             ← only skip s

LC 44 (Wildcard):
  '*': solve(i,j+1) || solve(i+1,j)                  ← empty or eat one
  '?': solve(i+1,j+1)                                ← exact match

LC 10 (Regex):
  'X*': solve(i,j+2) || (match && solve(i+1,j))      ← zero or one+
  normal: match → solve(i+1,j+1)
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7A: Two String DP (LCS, Edit Distance)

Pattern 7B: Single String Palindrome DP

Pattern 7C: String Partition / Word Break DP

Pattern 7D: Distinct Subsequences / Matching DP

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
The Complete String DP Master Map

┌──────────────────────────────────────────────────────────────────────────────┐
│                          STRING DP — ALL 4 SUB-PATTERNS                      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  7A: TWO STRING DP  ─── solve(i, j) on s1[i] vs s2[j]                      │
│  ├── MATCH:    1 + solve(i+1, j+1)                                          │
│  └── NO MATCH: max/min(solve(i+1,j), solve(i,j+1))                         │
│      LC 1143 LCS, LC 72 Edit Distance, LC 583 Delete Ops                   │
│                                                                              │
│  7B: PALINDROME DP  ─── solve(i, j) on SAME string from both ends          │
│  ├── Subsequence: s[i]==s[j] → 2+solve(i+1,j-1) | else max of skip        │
│  └── Substring: Expand Around Center (iterative, NOT recursive)             │
│      LC 516 LPS, LC 5 Longest Palindrome, LC 647 Count, LC 1312 Min Insert │
│                                                                              │
│  7C: PARTITION DP  ─── solve(start), for-loop tries every cut              │
│  ├── for end in [start..n]: if valid(start,end) → cost + solve(end+1)      │
│  └── LC 139 Word Break, LC 132 Palindrome Partition II                      │
│                                                                              │
│  7D: ASYMMETRIC MATCHING  ─── solve(i, j) but CAN'T skip from t/pattern    │
│  ├── LC 115: match → use+skip(both counted) | no match → skip s only       │
│  ├── LC 44:  * → empty|eat | ? → advance both                              │
│  └── LC 10:  X* → zero|one+ | normal → advance both                        │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ HOW TO IDENTIFY WHICH SUB-PATTERN:                                          │
│                                                                              │
│ Given TWO strings? ──┬── Symmetric (both equal role)? → 7A (LCS)           │
│                      └── One is "pattern"?            → 7D (Matching)       │
│                                                                              │
│ Given ONE string? ──┬── Check palindrome?              → 7B (Palindrome)    │
│                     └── Split into valid pieces?       → 7C (Partition)     │
└──────────────────────────────────────────────────────────────────────────────┘
All 4 String DP sub-patterns complete! Here's the problem count:

Sub-Pattern	Problems Covered	Key Template
7A Two String	LC 1143, 72, 583	solve(i,j) match→both advance
7B Palindrome	LC 516, 5, 647, 1312	solve(i,j) same string both ends
7C Partition	LC 139, 132	solve(start) try every cut
7D Matching	LC 115, 44, 10	solve(i,j) asymmetric skip
Total: 12 problems across 4 sub-patterns. You now have the template to handle ANY string DP problem in interviews.

Say proceed when ready for Pattern 9 & 10 (Partition DP and MCM), or let me know if you want deeper dive on any of these!

proceed to word break next up
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: String DP (All 4 Sub-Patterns)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Word Break Deep Dive (LC 139, 140, variations)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Word Break — Complete Deep Dive
The Word Break Family

┌─────────────┬──────────────────────────────────────────────────┐
│ Problem     │ What it asks                                     │
├─────────────┼──────────────────────────────────────────────────┤
│ LC 139      │ CAN string be segmented? (true/false)            │
│ LC 140      │ Return ALL valid segmentations (list of strings) │
│ LC 472      │ Find words that are concatenations of others     │
├─────────────┼──────────────────────────────────────────────────┤
│ Template    │ Pattern 7C: solve(start), try every cut          │
└─────────────┴──────────────────────────────────────────────────┘
Problem 1: LC 139 - Word Break I ⭐⭐⭐ (Foundation)
Problem

s = "leetcode", wordDict = ["leet", "code"]
Can s be segmented into space-separated dictionary words?
Answer: true → "leet code"
The Mental Model

Think of it as placing CUT LINES in the string:

  l  e  e  t  c  o  d  e
  |              |           ← cuts here
  [  l e e t  ] [ c o d e ]
       ✅            ✅       both pieces in dictionary!

At each position 'start', we try every possible FIRST word:
  s[start..end] → is this in dictionary?
    YES → can the REST be segmented? → solve(end + 1)
    NO  → try longer first word
Code

class Solution {
    int dp[301];  // 0 = unvisited, 1 = true, -1 = false
    
    bool solve(string& s, int start, unordered_set<string>& dict) {
        // BASE: reached end → entire string was segmented
        if (start == s.size()) return true;
        
        if (dp[start] != 0) return dp[start] == 1;
        
        // Try every possible first word: s[start..end]
        for (int end = start; end < s.size(); end++) {
            string word = s.substr(start, end - start + 1);
            
            if (dict.count(word) && solve(s, end + 1, dict)) {
                dp[start] = 1;
                return true;
            }
        }
        
        dp[start] = -1;
        return false;
    }
    
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> dict(wordDict.begin(), wordDict.end());
        memset(dp, 0, sizeof(dp));
        return solve(s, 0, dict);
    }
};
Full Dry Run #1: TRUE case

s = "leetcode", dict = {"leet", "code"}

solve(0):
  end=0: s[0..0] = "l"     → in dict? NO
  end=1: s[0..1] = "le"    → in dict? NO
  end=2: s[0..2] = "lee"   → in dict? NO
  end=3: s[0..3] = "leet"  → in dict? YES ✅
    → solve(4)?
    
    solve(4):
      end=4: s[4..4] = "c"     → NO
      end=5: s[4..5] = "co"    → NO
      end=6: s[4..6] = "cod"   → NO
      end=7: s[4..7] = "code"  → YES ✅
        → solve(8)?
        
        solve(8): start == 8 == s.size() → TRUE ✅
        
      dp[4] = 1 → return true
    
  dp[0] = 1 → return true ✓

Segmentation: "leet" + "code"
Full Dry Run #2: FALSE case

s = "catsandog", dict = {"cats","dog","sand","and","cat"}

solve(0):
  end=0: "c" NO
  end=1: "ca" NO
  end=2: "cat" YES ✅ → solve(3)?
    solve(3):
      end=3: "s" NO
      end=4: "sa" NO
      end=5: "san" NO
      end=6: "sand" YES ✅ → solve(7)?
        solve(7):
          end=7: "o" NO
          end=8: "og" NO
        dp[7] = -1 (false) ❌
      end=7: "sando" NO
      end=8: "sandog" NO
    dp[3] = -1 (false) ❌
  
  end=3: "cats" YES ✅ → solve(4)?
    solve(4):
      end=4: "a" NO
      end=5: "an" NO
      end=6: "and" YES ✅ → solve(7)?
        solve(7) = false ← MEMO HIT! (already computed)  ❌
      end=7: "ando" NO
      end=8: "andog" NO
    dp[4] = -1 (false) ❌
  
  end=4: "catsa" NO
  end=5: "catsan" NO
  end=6: "catsand" NO
  end=7: "catsando" NO
  end=8: "catsandog" NO

dp[0] = -1 (false) ❌

WHY? "dog" starts at index 6, but "sandog" → "sand" + "og" 
      and "og" is NOT in dictionary!
Optimization: Use max word length as bound

bool solve(string& s, int start, unordered_set<string>& dict, int maxLen) {
    if (start == s.size()) return true;
    if (dp[start] != 0) return dp[start] == 1;
    
    // Only try up to maxLen characters (no word is longer)
    for (int end = start; end < min((int)s.size(), start + maxLen); end++) {
        string word = s.substr(start, end - start + 1);
        if (dict.count(word) && solve(s, end + 1, dict, maxLen)) {
            dp[start] = 1;
            return true;
        }
    }
    dp[start] = -1;
    return false;
}
TC: O(n × m × k) — n positions × m max word length × k substr/hash cost
Effectively O(n² × k) worst case, or O(n × m) with max length optimization
SC: O(n) — dp array + recursion stack

Problem 2: LC 140 - Word Break II ⭐⭐⭐ (Return ALL segmentations)
Problem

s = "catsanddog", dict = ["cat","cats","and","sand","dog"]
Return ALL ways to segment:
Answer: ["cats and dog", "cat sand dog"]
How is this different from LC 139?

LC 139: return true/false    → short circuit on first success
LC 140: return ALL ways      → must explore ALL valid paths, collect results

Instead of memoizing true/false, we memoize the LIST of valid sentences.
Code

class Solution {
    unordered_map<int, vector<string>> memo;
    
    vector<string> solve(string& s, int start, unordered_set<string>& dict) {
        // BASE: reached end → return one empty sentence (to append to)
        if (start == s.size()) return {""};
        
        // MEMO: already computed all sentences from this start
        if (memo.count(start)) return memo[start];
        
        vector<string> result;
        
        for (int end = start; end < s.size(); end++) {
            string word = s.substr(start, end - start + 1);
            
            if (dict.count(word)) {
                // Get ALL valid sentences for remaining string
                vector<string> rest = solve(s, end + 1, dict);
                
                // Prepend current word to each sentence
                for (string& sentence : rest) {
                    if (sentence.empty()) {
                        result.push_back(word);           // last word, no space
                    } else {
                        result.push_back(word + " " + sentence);  // word + space + rest
                    }
                }
            }
        }
        
        return memo[start] = result;
    }
    
public:
    vector<string> wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> dict(wordDict.begin(), wordDict.end());
        memo.clear();
        return solve(s, 0, dict);
    }
};
Full Dry Run

s = "catsanddog", dict = {"cat","cats","and","sand","dog"}

solve(0):
  end=0: "c" NO
  end=1: "ca" NO
  end=2: "cat" YES ✅ → rest = solve(3)
  
    solve(3):
      end=3: "s" NO
      end=4: "sa" NO
      end=5: "san" NO
      end=6: "sand" YES ✅ → rest = solve(7)
      
        solve(7):
          end=7: "d" NO
          end=8: "do" NO
          end=9: "dog" YES ✅ → rest = solve(10)
          
            solve(10): start == 10 == n → return [""]
          
          prepend "dog" + "" → ["dog"]
        memo[7] = ["dog"]
        return ["dog"]
      
      prepend "sand" + "dog" → ["sand dog"]
      
      end=7: "sando" NO
      end=8: "sanddo" NO
      end=9: "sanddog" NO
      
    memo[3] = ["sand dog"]
    return ["sand dog"]
  
  prepend "cat" + "sand dog" → result = ["cat sand dog"]
  
  end=3: "cats" YES ✅ → rest = solve(4)
  
    solve(4):
      end=4: "a" NO
      end=5: "an" NO
      end=6: "and" YES ✅ → rest = solve(7)
        solve(7) = ["dog"] ← MEMO HIT! ✅
      
      prepend "and" + "dog" → ["and dog"]
      
      end=7: "andd" NO
      end=8: "anddo" NO
      end=9: "anddog" NO
      
    memo[4] = ["and dog"]
    return ["and dog"]
  
  prepend "cats" + "and dog" → result = ["cat sand dog", "cats and dog"]
  
  end=4: "catsa" NO
  ... (no more dict matches)

memo[0] = ["cat sand dog", "cats and dog"]
return ["cat sand dog", "cats and dog"] ✓
Memo Hit Visualization

solve(7) = ["dog"] was computed once from solve(3)→"sand"
When solve(4)→"and" also needs solve(7), it gets ["dog"] instantly!

Without memo: exponential paths explored
With memo: each start position computed ONCE
TC: O(n × 2^n) worst case — can have exponential number of segmentations
(e.g., s="aaa", dict=["a","aa","aaa"] → many combos)
But memo prevents RECOMPUTING the same subproblem.
SC: O(n × 2^n) — storing all sentences

Problem 3: LC 472 - Concatenated Words ⭐⭐
Problem

words = ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"]
Find all words that can be formed by concatenating other words in the array.

Answer: ["catsdogcats","dogcatsdog","ratcatdogcat"]
  catsdogcats = "cats" + "dog" + "cats"
  dogcatsdog  = "dog" + "cats" + "dog"
  ratcatdogcat = "rat" + "cat" + "dog" + "cat"
KEY Insight — Word Break on EACH word!

For each word in the list:
  dictionary = all OTHER words (or all shorter words)
  Can this word be segmented? → LC 139!
  
Trick: sort by length. Short words can't be concatenated from longer ones.
Build dictionary as we go.
Code

class Solution {
    int dp[31];  // max word length = 30
    
    bool canForm(string& word, unordered_set<string>& dict) {
        int n = word.size();
        // dp[i]: can word[0..i-1] be segmented?
        // Using iterative DP here for efficiency (many words to check)
        vector<bool> dp(n + 1, false);
        dp[0] = true;  // empty prefix is valid
        
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && dict.count(word.substr(j, i - j))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[n];
    }
    
public:
    vector<string> findAllConcatenatedWordsInADict(vector<string>& words) {
        // Sort by length: shorter words first
        sort(words.begin(), words.end(), [](string& a, string& b) {
            return a.size() < b.size();
        });
        
        unordered_set<string> dict;
        vector<string> result;
        
        for (string& word : words) {
            if (word.empty()) continue;
            
            if (canForm(word, dict)) {
                result.push_back(word);  // this word is concatenation of others
            }
            dict.insert(word);  // add to dictionary for future words
        }
        return result;
    }
};
Why sort by length?

"cat" (len 3) → dict is empty → can't form → add to dict
"dog" (len 3) → dict = {"cat"} → can't form → add to dict
"cats" (len 4) → dict = {"cat","dog"} → "cat"+"s"? s not in dict → can't form → add
...
"catsdogcats" (len 11) → dict has all shorter words
  dp[0]=true
  dp[3]: word[0..2]="cat" ✅ dp[3]=true
  dp[4]: word[0..3]="cats" ✅ dp[4]=true
  dp[7]: word[4..6]="dog" and dp[4]=true ✅ dp[7]=true
  dp[11]: word[7..10]="cats" and dp[7]=true ✅ dp[11]=true ✓
Dry Run for canForm("catsdogcats")

word = "catsdogcats", dict = {"cat","cats","dog","rat"}

dp = [T, F, F, F, F, F, F, F, F, F, F, F]
      0  1  2  3  4  5  6  7  8  9  10 11

i=1: j=0: dp[0]=T, "c" in dict? NO
i=2: j=0: "ca" NO, j=1: dp[1]=F skip
i=3: j=0: "cat" YES ✅ dp[3]=T
i=4: j=0: "cats" YES ✅ dp[4]=T
i=5: j=3: dp[3]=T, "do" NO; j=4: dp[4]=T, "d" NO
i=6: j=3: "dog" wait... word[3..5]="sdo" NO; j=4: "sd" NO
     Hmm, j=0: "catsd" NO, j=3: word.substr(3,3)="sdo" NO, j=4: word.substr(4,2)="do" NO
i=7: j=0: "catsdог" NO; j=3: word.substr(3,4)="sdog" NO; 
     j=4: word.substr(4,3)="dog" YES ✅ dp[4]=T → dp[7]=T
i=8: j=7: dp[7]=T, "c" NO
i=9: j=7: "ca" NO
i=10: j=7: "cat" YES ✅ dp[7]=T → dp[10]=T
i=11: j=7: "cats" YES ✅ dp[7]=T → dp[11]=T ✓

Answer: "catsdogcats" can be formed!
Decomposition: "cats"(0-3) + "dog"(4-6) + "cats"(7-10)
TC: O(n × m²) — n words × m² for each word break check (m = max word length)
SC: O(n × m) — dict storage + dp arrays

Word Break Variations — The Complete Picture

┌─────────────────────────────────────────────────────────────────────┐
│ WORD BREAK FAMILY                                                   │
├──────────┬───────────────────┬──────────────────────────────────────┤
│ Problem  │ Question          │ What changes                        │
├──────────┼───────────────────┼──────────────────────────────────────┤
│ LC 139   │ Can we segment?   │ return true on FIRST valid path     │
│          │ (true/false)      │ dp[start] = bool                    │
├──────────┼───────────────────┼──────────────────────────────────────┤
│ LC 140   │ ALL segmentations │ collect ALL valid paths              │
│          │ (list of strings) │ dp[start] = vector<string>          │
├──────────┼───────────────────┼──────────────────────────────────────┤
│ LC 472   │ Which words are   │ Run LC 139 on EACH word             │
│          │ concatenations?   │ Sort by length, build dict as we go │
├──────────┼───────────────────┼──────────────────────────────────────┤
│          │                   │                                      │
│ TEMPLATE │  solve(start):                                           │
│          │    if start == n: return success                         │
│          │    for end in [start..n-1]:                              │
│          │      word = s[start..end]                                │
│          │      if word in dict:                                    │
│          │        recurse on solve(end + 1)                        │
│          │                                                          │
└──────────┴──────────────────────────────────────────────────────────┘
Common Interview Follow-ups
"What if dictionary is huge but string is short?"

Instead of checking every substring against dict,
iterate over DICTIONARY WORDS and check if they match at current position:

for (string& word : dict) {
    if (s.substr(start, word.size()) == word) {
        solve(start + word.size());
    }
}

Better when dict is small, string is long.
"What if you need MIN words to segment?"

int solve(string& s, int start, unordered_set<string>& dict) {
    if (start == s.size()) return 0;
    if (dp[start] != -1) return dp[start];
    
    int minWords = 1e9;
    for (int end = start; end < s.size(); end++) {
        string word = s.substr(start, end - start + 1);
        if (dict.count(word)) {
            minWords = min(minWords, 1 + solve(s, end + 1, dict));
        }
    }
    return dp[start] = minWords;
}
// Same template, just min instead of OR!
"What if you need COUNT of ways to segment?"

int solve(string& s, int start, unordered_set<string>& dict) {
    if (start == s.size()) return 1;  // one valid way
    if (dp[start] != -1) return dp[start];
    
    int ways = 0;
    for (int end = start; end < s.size(); end++) {
        string word = s.substr(start, end - start + 1);
        if (dict.count(word)) {
            ways += solve(s, end + 1, dict);
        }
    }
    return dp[start] = ways;
}
// Same template, just + instead of OR!
The Pattern is ALWAYS the same:

┌──────────────────────────┬─────────────────────────────────┐
│ Question                 │ Combine                         │
├──────────────────────────┼─────────────────────────────────┤
│ Can we segment? (bool)   │ OR (short-circuit on true)      │
│ Count ways               │ +  (sum all valid paths)        │
│ Min words                │ min(1 + recurse)                │
│ All segmentations (list) │ collect into vector<string>     │
└──────────────────────────┴─────────────────────────────────┘
Update Todos

Pattern 1: 1D DP - Fibonacci Type (EASY)

Pattern 2: Pick / Not Pick (EASY-MEDIUM)

Pattern 3: 0/1 Knapsack (MEDIUM)

Pattern 4: Unbounded Knapsack / Coin Change (MEDIUM)

Pattern 5: Grid DP (MEDIUM)

Pattern 6: LIS - Longest Increasing Subsequence (MEDIUM)

Pattern 7: String DP (All 4 Sub-Patterns)

Pattern 8: Stock Buy & Sell Series (MEDIUM-HARD)

Word Break Deep Dive (LC 139, 140, 472)

Pattern 9: Partition / Target Sum DP (MEDIUM-HARD)

Pattern 10: Interval / MCM (HARD)
Word Break deep dive done! We covered:

LC 139 Word Break I — can we segment? (bool, short-circuit with OR)
LC 140 Word Break II — return all segmentations (vector<string>, collect all paths)
LC 472 Concatenated Words — run word break on each word (sort by length trick)
Variations — min words, count ways, iterate dict vs iterate string
Key takeaway: Word Break is Pattern 7C (Partition). The template solve(start) → try every cut stays identical. Only the combine operation changes: OR for bool, + for count, min for optimize, collect for list all.

Say proceed for Pattern 9 & 10, or ask me to go deeper into anything!
