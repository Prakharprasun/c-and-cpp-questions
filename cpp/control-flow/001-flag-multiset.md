# Predict the Output — Flag-Based Element Skipping

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int minimumCost(vector<int>& nums) {
    int num1 = nums[0];
    multiset<int> s;
    bool flag = false;

    for (auto i : nums) {
        if (flag == false) {
            flag = true;
        } else {
            s.insert(i);
        }
    }

    int result = num1 + *(s.begin()) + *(next(s.begin(), 1));
    return result;
}

int main() {
    vector<int> nums = {7, 3, 5, 1, 9};

    cout << minimumCost(nums);
    return 0;
}
```

---

## Question

What is the output of the program?

---

## Answer

```
11
```

---

## Explanation

* The first element of the vector is stored separately:

  ```
  num1 = 7
  ```
* A `multiset` stores **all elements except the first**

  * The first element is skipped using a boolean `flag`
* Inserted elements:

  ```
  {3, 5, 1, 9}
  ```
* `multiset` keeps elements sorted:

  ```
  {1, 3, 5, 9}
  ```
* The two smallest elements are accessed using iterators:

  * `s.begin()` → `1`
  * `next(s.begin(), 1)` → `3`
* Final computation:

  ```
  7 + 1 + 3 = 11
  ```

---

## Key Takeaways

* Range-based loops do not expose indices.
* Flags can be used to skip elements, but reduce clarity.
* `multiset` provides ordered access with non-trivial overhead.
* Iterator arithmetic is valid but easy to misread.
* Predict-the-output questions don’t require undefined behavior to be tricky.

---

## Notes

* Assumes `nums.size() >= 3`
* Program behavior is well-defined for valid input
