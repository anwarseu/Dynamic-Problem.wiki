**1. Fibonacci Sequence**
```kotlin
fun fibonacci(n: Int): Int {
    if (n <= 1) return n
    val fib = IntArray(n + 1)
    fib[0] = 0
    fib[1] = 1
    for (i in 2..n) {
        fib[i] = fib[i - 1] + fib[i - 2]
    }
    return fib[n]
}

fun main() {
    val n = 10
    println("Fibonacci number at position $n is ${fibonacci(n)}") // Output: 55
}
```

**2. Knapsack Problem**
```kotlin
fun knapsack(weights: IntArray, values: IntArray, capacity: Int): Int {
    val n = weights.size
    val dp = Array(n + 1) { IntArray(capacity + 1) }

    for (i in 1..n) {
        for (w in 1..capacity) {
            dp[i][w] = if (weights[i - 1] <= w) {
                maxOf(dp[i - 1][w], dp[i - 1][w - weights[i - 1]] + values[i - 1])
            } else {
                dp[i - 1][w]
            }
        }
    }
    return dp[n][capacity]
}

fun main() {
    val weights = intArrayOf(1, 3, 4, 5)
    val values = intArrayOf(1, 4, 5, 7)
    val capacity = 7
    println("Maximum value in knapsack is ${knapsack(weights, values, capacity)}") // Output: 9
}
```

3. Longest Common Subsequence (LCS)
```kotlin
fun lcs(str1: String, str2: String): Int {
    val m = str1.length
    val n = str2.length
    val dp = Array(m + 1) { IntArray(n + 1) }

    for (i in 1..m) {
        for (j in 1..n) {
            dp[i][j] = if (str1[i - 1] == str2[j - 1]) {
                dp[i - 1][j - 1] + 1
            } else {
                maxOf(dp[i - 1][j], dp[i][j - 1])
            }
        }
    }
    return dp[m][n]
}

fun main() {
    val str1 = "AGGTAB"
    val str2 = "GXTXAYB"
    println("Length of LCS is ${lcs(str1, str2)}") // Output: 4
}
```

**4. Coin Change Problem**
```kotlin
fun coinChange(coins: IntArray, amount: Int): Int {
    val dp = IntArray(amount + 1) { amount + 1 }
    dp[0] = 0

    for (i in 1..amount) {
        for (coin in coins) {
            if (i >= coin) {
                dp[i] = minOf(dp[i], dp[i - coin] + 1)
            }
        }
    }
    return if (dp[amount] > amount) -1 else dp[amount]
}

fun main() {
    val coins = intArrayOf(1, 2, 5)
    val amount = 11
    println("Minimum coins required: ${coinChange(coins, amount)}") // Output: 3
}
```

**5. Edit Distance (Levenshtein Distance)**
```kotlin
fun editDistance(str1: String, str2: String): Int {
    val m = str1.length
    val n = str2.length
    val dp = Array(m + 1) { IntArray(n + 1) }

    for (i in 0..m) {
        for (j in 0..n) {
            when {
                i == 0 -> dp[i][j] = j
                j == 0 -> dp[i][j] = i
                str1[i - 1] == str2[j - 1] -> dp[i][j] = dp[i - 1][j - 1]
                else -> dp[i][j] = 1 + minOf(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
            }
        }
    }
    return dp[m][n]
}

fun main() {
    val str1 = "sunday"
    val str2 = "saturday"
    println("Edit distance is ${editDistance(str1, str2)}") // Output: 3
}

```

**6. Longest Increasing Subsequence (LIS)**
```kotlin
fun longestIncreasingSubsequence(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    val dp = IntArray(nums.size) { 1 }

    for (i in nums.indices) {
        for (j in 0 until i) {
            if (nums[i] > nums[j]) {
                dp[i] = maxOf(dp[i], dp[j] + 1)
            }
        }
    }
    return dp.maxOrNull() ?: 1
}

fun main() {
    val nums = intArrayOf(10, 9, 2, 5, 3, 7, 101, 18)
    println("Length of LIS is ${longestIncreasingSubsequence(nums)}") // Output: 4
}

```

**7. Maximum Subarray Sum (Kadane's Algorithm)**
```kotlin
fun maxSubArray(nums: IntArray): Int {
    var maxSoFar = nums[0]
    var maxEndingHere = nums[0]

    for (i in 1 until nums.size) {
        maxEndingHere = maxOf(nums[i], maxEndingHere + nums[i])
        maxSoFar = maxOf(maxSoFar, maxEndingHere)
    }
    return maxSoFar
}

fun main() {
    val nums = intArrayOf(-2, 1, -3, 4, -1, 2, 1, -5, 4)
    println("Maximum subarray sum is ${maxSubArray(nums)}") // Output: 6
}

```

**8. Matrix Chain Multiplication**
```kotlin
fun matrixChainOrder(p: IntArray): Int {
    val n = p.size - 1
    val dp = Array(n) { IntArray(n) }

    for (length in 2..n) {
        for (i in 0..n - length) {
            val j = i + length - 1
            dp[i][j] = Int.MAX_VALUE
            for (k in i until j) {
                val cost = dp[i][k] + dp[k + 1][j] + p[i] * p[k + 1] * p[j + 1]
                if (cost < dp[i][j]) {
                    dp[i][j] = cost
                }
            }
        }
    }
    return dp[0][n - 1]
}

fun main() {
    val p = intArrayOf(1, 2, 3, 4)
    println("Minimum number of multiplications is ${matrixChainOrder(p)}") // Output: 18
}
```

**9. Subset Sum Problem**
```kotlin
fun isSubsetSum(set: IntArray, sum: Int): Boolean {
    val n = set.size
    val dp = Array(n + 1) { BooleanArray(sum + 1) }

    for (i in 0..n) {
        dp[i][0] = true
    }

    for (i in 1..n) {
        for (j in 1..sum) {
            dp[i][j] = dp[i - 1][j]
            if (j >= set[i - 1]) {
                dp[i][j] = dp[i][j] || dp[i - 1][j - set[i - 1]]
            }
        }
    }
    return dp[n][sum]
}

fun main() {
    val set = intArrayOf(3, 34, 4, 12, 5, 2)
    val sum = 9
    println("Subset with sum $sum exists: ${isSubsetSum(set, sum)}") // Output: true
}

```

**10. Minimum Path Sum in a Grid**
```kotlin
fun minPathSum(grid: Array<IntArray>): Int {
    val m = grid.size
    val n = grid[0].size
    val dp = Array(m) { IntArray(n) }

    dp[0][0] = grid[0][0]

    for (i in 1 until m) {
        dp[i][0] = dp[i - 1][0] + grid[i][0]
    }
    for (j in 1 until n) {
        dp[0][j] = dp[0][j - 1] + grid[0][j]
    }
    for (i in 1 until m) {
        for (j in 1 until n) {
            dp[i][j] = minOf(dp[i - 1][j], dp[i][j - 1]) + grid[i][j]
        }
    }
    return dp[m - 1][n - 1]
}

fun main() {
    val grid = arrayOf(
        intArrayOf(1, 3, 1),
        intArrayOf(1, 5, 1),
        intArrayOf(4, 2, 1)
    )
    println("Minimum path sum is ${minPathSum(grid)}") // Output: 7
}
```

**11. Partition Equal Subset Sum**
```kotlin
fun canPartition(nums: IntArray): Boolean {
    val totalSum = nums.sum()
    if (totalSum % 2 != 0) return false
    val target = totalSum / 2
    val dp = BooleanArray(target + 1)
    dp[0] = true

    for (num in nums) {
        for (j in target downTo num) {
            dp[j] = dp[j] || dp[j - num]
        }
    }
    return dp[target]
}

fun main() {
    val nums = intArrayOf(1, 5, 11, 5)
    println("Can partition: ${canPartition(nums)}") // Output: true
}
```
**12. House Robber**
```kotlin
fun rob(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    if (nums.size == 1) return nums[0]

    val dp = IntArray(nums.size)
    dp[0] = nums[0]
    dp[1] = maxOf(nums[0], nums[1])

    for (i in 2 until nums.size) {
        dp[i] = maxOf(dp[i - 1], dp[i - 2] + nums[i])
    }
    return dp.last()
}

fun main() {
    val nums = intArrayOf(2, 7, 9, 3, 1)
    println("Maximum amount that can be robbed: ${rob(nums)}") // Output: 12
}
```

13. Rod Cutting
```kotlin
fun rodCutting(prices: IntArray, n: Int): Int {
    val dp = IntArray(n + 1)
    for (i in 1..n) {
        var maxVal = Int.MIN_VALUE
        for (j in 0 until i) {
            maxVal = maxOf(maxVal, prices[j] + dp[i - j - 1])
        }
        dp[i] = maxVal
    }
    return dp[n]
}

fun main() {
    val prices = intArrayOf(1, 5, 8, 9, 10, 17, 17, 20)
    val length = 8
    println("Maximum obtainable value: ${rodCutting(prices, length)}") // Output: 22
}
```

**14. Palindrome Partitioning**
```kotlin
fun minCut(s: String): Int {
    val n = s.length
    val dp = IntArray(n) { it }
    val palindrome = Array(n) { BooleanArray(n) }

    for (i in 0 until n) {
        for (j in 0..i) {
            if (s[i] == s[j] && (i - j < 2 || palindrome[j + 1][i - 1])) {
                palindrome[j][i] = true
                dp[i] = if (j == 0) 0 else minOf(dp[i], dp[j - 1] + 1)
            }
        }
    }
    return dp[n - 1]
}

fun main() {
    val s = "aab"
    println("Minimum cuts needed: ${minCut(s)}") // Output: 1
}
```

**20. Word Break**
```kotlin
fun wordBreak(s: String, wordDict: List<String>): Boolean {
    val wordSet = wordDict.toSet()
    val dp = BooleanArray(s.length + 1) { false }
    dp[0] = true

    for (i in 1..s.length) {
        for (j in 0 until i) {
            if (dp[j] && s.substring(j, i) in wordSet) {
                dp[i] = true
                break
            }
        }
    }

    return dp[s.length]
}

fun main() {
    val s = "leetcode"
    val wordDict = listOf("leet", "code")
    println(wordBreak(s, wordDict)) // Output: true

    val s2 = "applepenapple"
    val wordDict2 = listOf("apple", "pen")
    println(wordBreak(s2, wordDict2)) // Output: true

    val s3 = "catsandog"
    val wordDict3 = listOf("cats", "dog", "sand", "and", "cat")
    println(wordBreak(s3, wordDict3)) // Output: false
}

```

**21. Longest Palindromic Subsequence**
```kotlin
fun longestPalindromeSubseq(s: String): Int {
    val n = s.length
    val dp = Array(n) { IntArray(n) }

    for (i in n - 1 downTo 0) {
        dp[i][i] = 1
        for (j in i + 1 until n) {
            dp[i][j] = if (s[i] == s[j]) {
                dp[i + 1][j - 1] + 2
            } else {
                maxOf(dp[i + 1][j], dp[i][j - 1])
            }
        }
    }
    return dp[0][n - 1]
}

fun main() {
    val s = "bbbab"
    println("Length of the longest palindromic subsequence: ${longestPalindromeSubseq(s)}") // Output: 4
}
```

**22. Jump Game**
```kotlin
fun canJump(nums: IntArray): Boolean {
    var lastGoodIndex = nums.size - 1
    for (i in nums.size - 2 downTo 0) {
        if (i + nums[i] >= lastGoodIndex) {
            lastGoodIndex = i
        }
    }
    return lastGoodIndex == 0
}

fun main() {
    val nums = intArrayOf(2, 3, 1, 1, 4)
    println("Can jump to the last index: ${canJump(nums)}") // Output: true
}

```

**23. Unique Paths**
```kotlin
fun uniquePaths(m: Int, n: Int): Int {
    val dp = Array(m) { IntArray(n) { 1 } }

    for (i in 1 until m) {
        for (j in 1 until n) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
        }
    }
    return dp[m - 1][n - 1]
}

fun main() {
    val m = 3
    val n = 7
    println("Number of unique paths: ${uniquePaths(m, n)}") // Output: 28
}
```

**24. Burst Balloons**
```kotlin
fun maxCoins(nums: IntArray): Int {
    val n = nums.size
    val newNums = IntArray(n + 2)
    newNums[0] = 1
    newNums[n + 1] = 1
    for (i in 1..n) {
        newNums[i] = nums[i - 1]
    }

    val dp = Array(n + 2) { IntArray(n + 2) }

    for (length in 1..n) {
        for (left in 1..n - length + 1) {
            val right = left + length - 1
            for (k in left..right) {
                dp[left][right] = maxOf(dp[left][right],
                    newNums[left - 1] * newNums[k] * newNums[right + 1] +
                            dp[left][k - 1] + dp[k + 1][right])
            }
        }
    }
    return dp[1][n]
}

fun main() {
    val nums = intArrayOf(3, 1, 5, 8)
    println("Maximum coins: ${maxCoins(nums)}") // Output: 167
}
```

**25. Wildcard Matching**
```kotlin
fun isMatch(s: String, p: String): Boolean {
    val m = s.length
    val n = p.length
    val dp = Array(m + 1) { BooleanArray(n + 1) }

    dp[0][0] = true

    for (j in 1..n) {
        if (p[j - 1] == '*') {
            dp[0][j] = dp[0][j - 1]
        }
    }

    for (i in 1..m) {
        for (j in 1..n) {
            dp[i][j] = if (p[j - 1] == '*') {
                dp[i][j - 1] || dp[i - 1][j]
            } else if (p[j - 1] == '?' || s[i - 1] == p[j - 1]) {
                dp[i - 1][j - 1]
            } else {
                false
            }
        }
    }

    return dp[m][n]
}

fun main() {
    val s = "adceb"
    val p = "*a*b"
    println("Does the string match the pattern: ${isMatch(s, p)}") // Output: true
}
```
