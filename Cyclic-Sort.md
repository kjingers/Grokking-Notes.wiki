# Cyclic Sort
Iterate through the list. If the current number is not in it's correct index, then swap it with the number in it's correct index. Only move on to the next index once you have the correct number in the current index.
```
def cyclic_sort(nums):

  i = 0
  while i < len(nums):
    # j is the index that the current num should be in
    j = nums[i] - 1
    if nums[i] != nums[j]:
      nums[i], nums[j] = nums[j], nums[i]
    else:
      i += 1

  return nums
```