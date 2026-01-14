## Predict the Output — Recursive `main()`

```cpp
#include <bits/stdc++.h>
using namespace std;

int n = 0, x;

int main() {
    static long long sum = 0;
    static int i = 0;

    if (n == 0)
        cin >> n;

    i++;

    if (i <= n) {
        cin >> x;
        sum += x;

        if (i == n)
            cout << sum;

        return main();
    }
    return 0;
}
```

### Question

**Input**

```
5
1 2 3 4 5
```

What is the output?

---

### Answer

```
15
```

---

### Explanation

* `main()` is called recursively.
* `sum` and `i` are `static`, so their values persist across recursive calls.
* `n` is global and read only once.
* Each recursive call reads one integer and adds it to `sum`.
* Output is produced when `i == n`, before recursion terminates.
* Further calls do not produce output.

---

### Key Takeaways

* `main()` can be called recursively.
* `static` variables inside functions preserve state across calls.
* Output can occur before recursion fully unwinds.
* Code that appears unusual can still be well-defined.

---

### Attribution

This question is inspired by a Codeforces blog post by **TryOmar**.

Original discussion:
https://codeforces.com/blog/entry/103617
