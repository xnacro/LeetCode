<p align="center">
  <img src="assets/binary-search.svg" width="100%" alt="Java DSA field notes by xnacro. Binary search finds 23 in a sorted array by checking 11, then 31, then 23.">
</p>

# My LeetCode notebook in Java

I’m using this repository to practice data structures and algorithms in Java. The question I want to get better at answering is *what can I safely skip?* Sometimes a sorted array lets me discard half the input. Sometimes a `HashMap` lets me skip a second pass.

**[Browse problem folders](https://github.com/xnacro/LeetCode/tree/main) · [Follow the commit history](https://github.com/xnacro/LeetCode/commits/main/)**

## Inside the animation

Find **23** in `[2, 5, 8, 11, 23, 31, 42, 56]`. Each row shows the indices still in play before the next comparison.

| Search range | Middle value | What I know now |
| :--- | :--- | :--- |
| `0 … 7` | `a[3] = 11` | Everything through index 3 is too small. |
| `4 … 7` | `a[5] = 31` | Everything from index 5 onward is too large. |
| `4 … 4` | `a[4] = 23` | Found it. Return index 4. |

<details>
<summary><strong>Read the Java behind the animation</strong></summary>

```java
// Input must be sorted in ascending order.
static int binarySearch(int[] values, int target) {
    int low = 0;
    int high = values.length - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (values[mid] == target) return mid;

        if (values[mid] < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return -1;
}
```

The loop keeps both endpoints in play. That final `low == high` comparison is exactly where this example finds 23. Each miss discards at least half the remaining values, giving **O(log n)** time and **O(1)** extra space.

</details>

## Solution archive

Synced problems get their own folders with the problem details and submitted code. Open the `.java` file in a folder to read my implementation.

<details>
<summary><strong>Connect LeetCode and import past solutions</strong></summary>

1. Install [LeetBridge for Chrome](https://chromewebstore.google.com/detail/leetbridge-leetcode-to-gi/gbaehcgejpbkdpmihkhapjkinclpajko) in the browser you use for LeetCode.
2. Connect GitHub from the extension. Grant access to **only** `xnacro/LeetCode` and select it as the destination.
3. In the extension popup, turn **repository README updates off** to preserve this page. Keep automatic solution syncing on.
4. Sign in to LeetCode and run the extension’s history import. It saves the latest accepted submission for each problem and language.
5. For future problems, submit from that browser. After an **Accepted** result, check the repository’s commit history and open the new solution file.

</details>
