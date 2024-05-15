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

```kotlin
```

```kotlin
```

```kotlin
```
