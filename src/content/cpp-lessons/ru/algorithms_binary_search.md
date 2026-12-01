---
title: "Бинарный поиск"
description: "Бинарный поиск"
pubDate: 2026-12-01
tags: ["C++", "algorithms", "binary-search"]
lang: "ru"
lessonNumber: 4
subcategory: "algorithms"
author: "Stanislav Talanov"
---
<span style="color: #089c00ff;">Binary Search</span> | <span style="color: #7da8e1ff;">Бинарный поиск</span> — это алгоритм поиска в отсортированном массиве, который на каждом шаге отбрасывает половину вариантов. Сравнивая искомое значение с элементом в середине, алгоритм решает, в какой половине продолжать поиск — левой или правой.

Представьте, что вы ищете слово в бумажном словаре. Вы открываете его примерно на середине, смотрите, до или после нужного слова вы оказались, и повторяете то же самое с нужной половиной. Именно так бинарный поиск сужает область поиска вдвое на каждом шаге.

<details>
    <summary>Код типовой реализации Binary Search</summary>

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
        return -1; // Не найдено
    }

    int main() {
        vector<int> arr = {-1, 0, 3, 5, 9, 12};
        cout << binarySearch(arr, 9) << endl;  // Вывод: 4
        cout << binarySearch(arr, 2) << endl;  // Вывод: -1
        return 0;
    }
```
</details>

## Детали

### Ключевые свойства
- Работает **только** на отсортированных данных (или на данных с монотонным свойством).
- На каждом шаге область поиска сокращается вдвое.
- Сложность: `O(log N)` по времени, `O(1)` по памяти (итеративная версия).

### Как работает (по шагам)
1. Задать границы поиска: `left = 0`, `right = N - 1`.
2. Пока `left <= right`:
   - Вычислить середину: `mid = left + (right - left) / 2`.
   - Если `arr[mid] == target` — вернуть `mid`.
   - Если `arr[mid] < target` — искать в правой половине: `left = mid + 1`.
   - Иначе — искать в левой половине: `right = mid - 1`.
3. Если цикл завершился, элемент не найден — вернуть `-1`.

### Где применяется
- <span style="color: #7da8e1ff;">Поиск в отсортированном массиве</span>: классический поиск элемента или его позиции вставки.
- <span style="color: #7da8e1ff;">Поиск границ</span>: первое/последнее вхождение элемента (`lower_bound` / `upper_bound`).
- <span style="color: #7da8e1ff;">Бинарный поиск по ответу</span>: когда нужно найти минимальное/максимальное значение, удовлетворяющее монотонному условию (задачи на «минимизировать максимум»).
- <span style="color: #7da8e1ff;">Поиск в повёрнутом массиве</span>: модификация для массива, отсортированного со сдвигом.

### Важные тонкости
- <span style="color: #089c00ff;">`mid = left + (right - left) / 2`</span> вместо `(left + right) / 2` — защита от переполнения `int`.
- <span style="color: #089c00ff;">`while (left <= right)`</span> — для поиска точного элемента; <span style="color: #089c00ff;">`while (left < right)`</span> — для поиска границы (когда ответ — это `left` после цикла).
- <span style="color: #ff3f3fff;">Не забывайте</span> про монотонность: бинарный поиск применим только там, где условие меняет знак ровно один раз.

<br>

## Пример задач с leetcode

Разберём 3 типовые задачи с LeetCode — от простой к средней. Для каждой я привел ключевую идею, код и краткое пояснение.

### 1. LeetCode 704 — Binary Search (Easy)

<span style="color: #1fb3f3ff;">[🔗 ссылка на leetcode](https://leetcode.com/problems/binary-search/description/)</span><br>
<span style="color: #f31fdaff;">Условие:</span><br>Дан отсортированный по возрастанию массив `nums` и число `target`. Вернуть индекс `target`, если он существует, иначе `-1`.

<span style="color: #089c00ff;">Решение:</span><br>Классический бинарный поиск с закрытыми границами `[left, right]`.

<details>
    <summary>Код решения</summary>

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

<span style="color: #ea6500ff;">Сложность: </span>`O(log N)` по времени, `O(1)` по памяти.

---

### 2. LeetCode 34 — Find First and Last Position of Element in Sorted Array (Medium)

<span style="color: #1fb3f3ff;">[🔗 ссылка на leetcode](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/)</span><br>

<span style="color: #f31fdaff;">Условие:</span><br>Дан отсортированный массив `nums` и число `target`. Найти диапазон `[first, last]`, в котором встречается `target`. Если `target` нет — вернуть `[-1, -1]`.

<span style="color: #089c00ff;">Решение:</span><br>Два бинарных поиска: один ищет **левое** вхождение (первый индекс, где `nums[mid] >= target`), второй — **правое** (первый индекс, где `nums[mid] > target`, минус один).

<details>
    <summary>Код решения</summary>

```cpp
vector<int> searchRange(vector<int>& nums, int target) 
{
    int n = nums.size();
    if (n == 0) return {-1, -1};
    
    // Левая граница: первое вхождение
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
    
    // Правая граница: последнее вхождение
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

<span style="color: #ea6500ff;">Сложность: </span> `O(log N)` по времени, `O(1)` по памяти.<br>
<span style="color: #04cef7ff;">Ключевая фишка: </span>Разделение на два поиска — левой и правой границы — позволяет корректно обрабатывать дубликаты.

---

### 3. LeetCode 875 — Koko Eating Bananas (Medium)

<span style="color: #1fb3f3ff;">[🔗 ссылка на leetcode](https://leetcode.com/problems/koko-eating-bananas/description/)</span><br>

<span style="color: #f31fdaff;">Условие:</span><br>Есть `n` куч бананов `piles[i]` и `h` часов. Коко ест бананы со скоростью `k` бананов в час: за час она выбирает одну кучу и съедает из неё до `k` бананов, остаток остаётся на следующий час (но в той же куче нельзя есть в следующий час, если не переключилась). Вернуть минимальную скорость `k`, при которой она успеет съесть всё за `h` часов.

<span style="color: #089c00ff;">Решение:</span><br>Бинарный поиск **по ответу**. Ответ `k` лежит в диапазоне `[1, max(piles)]`. Проверяем: можно ли съесть всё за `h` часов при данной скорости `k`? Если да — пробуем меньшую скорость, иначе — большую.

<details>
    <summary>Код решения</summary>

```cpp
int minEatingSpeed(vector<int>& piles, int h) 
{
    int left = 1;
    int right = *max_element(piles.begin(), piles.end());
    int answer = right;
    
    while (left <= right) 
    {
        int mid = left + (right - left) / 2;
        
        // Считаем, сколько часов нужно при скорости mid
        long long hours = 0;
        for (int pile : piles) 
        {
            hours += (pile + mid - 1) / mid;  // ceil(pile / mid)
        }
        
        if (hours <= h) 
        {
            answer = mid;
            right = mid - 1;  // Пробуем меньшую скорость
        }
        else 
        {
            left = mid + 1;   // Нужна большая скорость
        }
    }
    return answer;
}
```
</details><br>

<span style="color: #ea6500ff;">Сложность: </span> `O(N log M)`, где `M` — максимальное число бананов в куче.<br>
<span style="color: #04cef7ff;">Ключевая фишка: </span>Бинарный поиск по ответу работает, потому что свойство «успеть за `h` часов» монотонно: если можно при скорости `k`, то можно и при любой скорости `> k`.

---

## Полезные приёмы для использования Binary Search на задачах Leetcode

- <span style="color: #0d8c2aff;">Проверяйте монотонность</span> — перед применением бинарного поиска убедитесь, что условие монотонно (если истинно в точке `x`, то истинно и во всех точках `> x` или `< x`).
- <span style="color: #0d8c2aff;">Правильный `mid`</span> — используйте `left + (right - left) / 2`, чтобы избежать переполнения. Для поиска правой границы иногда нужен `mid = left + (right - left + 1) / 2`.
- <span style="color: #0d8c2aff;">Шаблон `lower_bound`</span> — для поиска первого элемента `>= target` используйте `while (left < right)` с `right = mid` и `left = mid + 1`. После цикла `left` — ответ.
- <span style="color: #0d8c2aff;">Бинарный поиск по ответу</span> — если задача просит «минимизировать максимум» или «максимизировать минимум», скорее всего, это бинарный поиск по ответу. Определите границы и функцию проверки `check(x)`.
- <span style="color: #0d8c2aff;">Встроенные функции C++</span> — `lower_bound` и `upper_bound` из `<algorithm>` уже реализуют бинарный поиск для отсортированных контейнеров. Используйте их, когда не нужно писать свой цикл.