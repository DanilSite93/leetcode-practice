# Two Sum

## Условие
Дан массив nums и число target.  
Найти индексы двух чисел, сумма которых равна target.

---

## Моё первое решение (brute force)

```python
def twoSum(nums, target):
    n = len(nums)
    for i in range(n):
        for j in range(i + 1, n):
            if nums[i] + nums[j] == target:
                return [i, j]


УЛучшенное решение
```python
def twoSum(nums, target):
    n = len(nums)
    for i in range(n):
        for j in range(i + 1, n):
            if nums[i] + nums[j] == target:
                return [i, j]
