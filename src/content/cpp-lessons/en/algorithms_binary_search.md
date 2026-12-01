---
title: "Binary Search"
description: "Binary Search"
pubDate: 2026-12-01
tags: ["C++", "algorithms", "binary-search"]
lang: "en"
lessonNumber: 4
subcategory: "algorithms"
author: "Stanislav Talanov"
---
<span style="color: #089c00ff;">Binary Search</span> — is a search algorithm for sorted arrays that discards half of the candidates at each step. By comparing the target value with the middle element, the algorithm decides which half to continue searching in — the left or the right.

Imagine looking up a word in a paper dictionary. You open it roughly in the middle, check whether you've landed before or after the word you need, and repeat the same with the relevant half. That's exactly how binary search halves the search area at each step.

<details>
    <summary>Typical Binary Search implementation code</summary>

``` c++
    // Binary Search implementation (iterative)

    #include <iostream>
    #include <vector>

    using namespace std;

    int binarySearch(const vector<int>& arr, int target) 
    {
        int left = 0;
        int right = arr.size() - 1;

        while (left <= right) 
        {
            int mid = left + (right - left) / 2;

            if (arr[mid] == target) 
            {
                return mid;
            }
            else if (arr[mid] < target) 
            {
                left = mid + 1;
            }
            else 
            {
                right = mid - 1;
            }
        }
        return -1; // Not found
    }

    int main() {
        vector<int> arr = {-1, 0, 3, 5, 9, 12};
        cout << binarySearch(arr, 9) << endl;  // Output: 4
        cout << binarySearch(arr, 2) << endl;  // Output: -1
        return 0;
    }
```
</details>

## Details

### Key properties
- Works **only** on sorted data (or data with a monotonic property).
- The search area is halved at each step.
- Complexity: `O(log N)` time, `O(1)` space (iterative version).

### How it works (step by step)
1. Set the search bounds: `left = 0`, `right = N - 1`.
2. While `left <= right`:
   - Compute the middle: `mid = left + (right - left) / 2`.
   - If `arr[mid] == target` — return `mid`.
   - If `arr[mid] < target` — search in the right half: `left = mid + 1`.
   - Otherwise — search in the left half: `right = mid - 1`.
3. If the loop finishes, the element was not found — return `-1`.

### Where it's used
- <span style="color: #7da8e1ff;">Searching in a sorted array</span>: the classic search for an element or its insertion position.
- <span style="color: #7da8e1ff;">Finding bounds</span>: the first/last occurrence of an element (`lower_bound` / `upper_bound`).
- <span style="color: #7da8e1ff;">Binary search on the answer</span>: when you need to find the minimum/maximum value satisfying a monotonic condition (minimize-the-maximum problems).
- <span style="color: #7da8e1ff;">Searching in a rotated array</span>: a modification for an array sorted with a shift.

### Important subtleties
- <span style="color: #089c00ff;">`mid = left + (right - left) / 2`</span> instead of `(left + right) / 2` — protects against `int` overflow.
- <span style="color: #089c00ff;">`while (left <= right)`</span> — for finding an exact element; <span style="color: #089c00ff;">`while (left < right)`</span> — for finding a bound (when the answer is `left` after the loop).
- <span style="color: #ff3f3fff;">Don't forget</span> about monotonicity: binary search only applies where the condition changes sign exactly once.

<br>

## Example LeetCode problems

Let's go through 3 typical LeetCode problems — from easy to medium. For each one, I've provided the key idea, the code, and a brief explanation.

### 1. LeetCode 704 — Binary Search (Easy)

<span style="color: #1fb3f3ff;">[🔗 leetcode link](https://leetcode.com/problems/binary-search/description/)</span><br>
<span style="color: #f31fdaff;">Problem:</span><br>Given an array `nums` sorted in ascending order and a number `target`. Return the index of `target` if it exists, otherwise `-1`.

<span style="color: #089c00ff;">Solution:</span><br>Classic binary search with closed bounds `[left, right]`.

<details>
    <summary>Solution code</summary>

```cpp
int search(vector<int>& nums, int target) 
{
    int left = 0;
    int right = nums.size() - 1;
    
    while (left <= right) 
    {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) 
        {
            return mid;
        }
        else if (nums[mid] < target) 
        {
            left = mid + 1;
        }
        else 
        {
            right = mid - 1;
        }
    }
    return -1;
}
```
</details><br>

<span style="color: #ea6500ff;">Complexity: </span>`O(log N)` time, `O(1)` space.

---

### 2. LeetCode 34 — Find First and Last Position of Element in Sorted Array (Medium)

<span style="color: #1fb3f3ff;">[🔗 leetcode link](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/)</span><br>

<span style="color: #f31fdaff;">Problem:</span><br>Given a sorted array `nums` and a number `target`. Find the range `[first, last]` in which `target` occurs. If `target` is absent — return `[-1, -1]`.

<span style="color: #089c00ff;">Solution:</span><br>Two binary searches: one finds the **left** occurrence (the first index where `nums[mid] >= target`), the other finds the **right** one (the first index where `nums[mid] > target`, minus one).

<details>
    <summary>Solution code</summary>

```cpp
vector<int> searchRange(vector<int>& nums, int target) 
{
    int n = nums.size();
    if (n == 0) return {-1, -1};
    
    // Left bound: first occurrence
    int left = 0, right = n - 1;
    int first = -1;
    while (left <= right) 
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] >= target) 
        {
            if (nums[mid] == target) first = mid;
            right = mid - 1;
        }
        else 
        {
            left = mid + 1;
        }
    }
    
    if (first == -1) return {-1, -1};
    
    // Right bound: last occurrence
    left = 0, right = n - 1;
    int last = -1;
    while (left <= right) 
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] <= target) 
        {
            if (nums[mid] == target) last = mid;
            left = mid + 1;
        }
        else 
        {
            right = mid - 1;
        }
    }
    
    return {first, last};
}
```
</details><br>

<span style="color: #ea6500ff;">Complexity: </span> `O(log N)` time, `O(1)` space.<br>
<span style="color: #04cef7ff;">Key trick: </span>Splitting into two searches — for the left and right bound — lets you handle duplicates correctly.

---

### 3. LeetCode 875 — Koko Eating Bananas (Medium)

<span style="color: #1fb3f3ff;">[🔗 leetcode link](https://leetcode.com/problems/koko-eating-bananas/description/)</span><br>

<span style="color: #f31fdaff;">Problem:</span><br>There are `n` piles of bananas `piles[i]` and `h` hours. Koko eats bananas at a speed of `k` bananas per hour: in one hour she picks one pile and eats up to `k` bananas from it, the remainder stays for the next hour (but she can't keep eating from the same pile in the next hour unless she switches). Return the minimum speed `k` at which she can finish everything within `h` hours.

<span style="color: #089c00ff;">Solution:</span><br>Binary search **on the answer**. The answer `k` lies in the range `[1, max(piles)]`. We check: can everything be eaten within `h` hours at this speed `k`? If yes — try a lower speed, otherwise — a higher one.

<details>
    <summary>Solution code</summary>

```cpp
int minEatingSpeed(vector<int>& piles, int h) 
{
    int left = 1;
    int right = *max_element(piles.begin(), piles.end());
    int answer = right;
    
    while (left <= right) 
    {
        int mid = left + (right - left) / 2;
        
        // Count how many hours are needed at speed mid
        long long hours = 0;
        for (int pile : piles) 
        {
            hours += (pile + mid - 1) / mid;  // ceil(pile / mid)
        }
        
        if (hours <= h) 
        {
            answer = mid;
            right = mid - 1;  // Try a lower speed
        }
        else 
        {
            left = mid + 1;   // Need a higher speed
        }
    }
    return answer;
}
```
</details><br>

<span style="color: #ea6500ff;">Complexity: </span> `O(N log M)`, where `M` is the maximum number of bananas in a pile.<br>
<span style="color: #04cef7ff;">Key trick: </span>Binary search on the answer works because the property "finish within `h` hours" is monotonic: if it's possible at speed `k`, it's also possible at any speed `> k`.

---

## Useful techniques for using Binary Search on LeetCode problems

- <span style="color: #0d8c2aff;">Check monotonicity</span> — before applying binary search, make sure the condition is monotonic (if it's true at point `x`, it's also true at all points `> x` or `< x`).
- <span style="color: #0d8c2aff;">Correct `mid`</span> — use `left + (right - left) / 2` to avoid overflow. For finding the right bound, you sometimes need `mid = left + (right - left + 1) / 2`.
- <span style="color: #0d8c2aff;">`lower_bound` template</span> — to find the first element `>= target`, use `while (left < right)` with `right = mid` and `left = mid + 1`. After the loop, `left` is the answer.
- <span style="color: #0d8c2aff;">Binary search on the answer</span> — if a problem asks to "minimize the maximum" or "maximize the minimum", it's most likely binary search on the answer. Define the bounds and a `check(x)` function.
- <span style="color: #0d8c2aff;">C++ built-in functions</span> — `lower_bound` and `upper_bound` from `<algorithm>` already implement binary search for sorted containers. Use them when you don't need to write your own loop.