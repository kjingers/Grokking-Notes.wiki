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