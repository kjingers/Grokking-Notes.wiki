As we know, whenever we are given a sorted Array or LinkedList or Matrix, and we are asked to find a certain element, the best algorithm we can use is the Binary Search.

```
start = 0
end = len(arr) - 1
middle = start + (end - start) / 2
```
If `key < arr[middle]`:
```
end = middle - 1
```
If `key > arr[middle]`:
```
start = middle + 1
```

# Order-agnostic Binary Search
```
def binary_search(arr, key):
  start = 0
  end = len(arr) - 1
  isAscending = arr[end] > arr[start]

  while end >= start:
    mid = start + (end - start) // 2

    if arr[mid] == key:
      return mid
    
    if isAscending:
      # In first half
      if key < arr[mid]:
        end = mid - 1
      # In second half
      else:
        start = mid + 1
    else:
      # In first half
      if key > arr[mid]:
        end = mid - 1
      # In second half
      else:
        start = mid + 1

  return -1


def main():
  print(binary_search([4, 6, 10], 10))
  print(binary_search([1, 2, 3, 4, 5, 6, 7], 5))
  print(binary_search([10, 6, 4], 10))
  print(binary_search([10, 6, 4], 4))


main()

```