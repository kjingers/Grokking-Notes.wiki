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
# Ceiling of a Number
Same idea as a normal binary search, except if the number doesn't exist in the array, then the index of start when the loop breaks will point to the next larger element (start = end + 1)
```
def search_ceiling_of_a_number(arr, key):

  # If key is greater than the largest element, return -1
  if key > arr[-1]:
    return -1

  start = 0
  end = len(arr) - 1


  while start <= end:
    mid = start + (end - start) // 2

    if arr[mid] == key:
      return mid

    # First Half
    if key < arr[mid]:
      end = mid - 1
    # Second Half
    else:
      start = mid + 1
  
  return start


def main():
  print(search_ceiling_of_a_number([4, 6, 10], 6))
  print(search_ceiling_of_a_number([1, 3, 8, 10, 15], 12))
  print(search_ceiling_of_a_number([4, 6, 10], 17))
  print(search_ceiling_of_a_number([4, 6, 10], -1))


main()

```
# Floor in a Sorted Array
Same as above, except we need to check if `key < arr[0]` and also return arr[end] when the loop breaks.
```
def search_floor_of_a_number(arr, key):
  if key < arr[0]:  # if the 'key' is smaller than the smallest element
    return -1

  start, end = 0, len(arr) - 1
  while start <= end:
    mid = start + (end - start) // 2
    if key < arr[mid]:
      end = mid - 1
    elif key > arr[mid]:
      start = mid + 1
    else:  # found the key
      return mid

  # since the loop is running until 'start <= end', so at the end of the while loop, 'start == end+1'
  # we are not able to find the element in the given array, so the next smaller number will be arr[end]
  return end


def main():
  print(search_floor_of_a_number([4, 6, 10], 6))
  print(search_floor_of_a_number([1, 3, 8, 10, 15], 12))
  print(search_floor_of_a_number([4, 6, 10], 17))
  print(search_floor_of_a_number([4, 6, 10], -1))


main()

```
# Find Smallest Letter Greater Than Target
My solution was a bit longer than real solution. 

```
def search_next_letter(letters, key):

  if len(letters) < 1:
    return None

  # If greater than largest, than return arr[0]
  if key >= letters[-1]:
    return letters[0]

  start = 0
  end = len(letters) - 1

  while start <= end:
    mid = start + (end - start) // 2

    # Return letters[mid + 1]
    # Already accounted for rollover case before loop
    if key == letters[mid]:
        return letters[mid + 1]
    
    # First Half
    if key < letters[mid]:
      end = mid - 1
    else:
      start = mid + 1
  
  return letters[start]


def main():
  print(search_next_letter(['a', 'c', 'f', 'h'], 'f'))
  print(search_next_letter(['a', 'c', 'f', 'h'], 'b'))
  print(search_next_letter(['a', 'c', 'f', 'h'], 'm'))


main()

```
## Solution provided
Really, just needed normal binary search. Don't need to check if we ever find match. Instead, change start even if equal. That way, start will end up as start = end + 1.

Second, just return[start % n] to account for wrap around.
```
def search_next_letter(letters, key):
  n = len(letters)

  start, end = 0, n - 1
  while start <= end:
    mid = start + (end - start) // 2
    if key < letters[mid]:
      end = mid - 1
    else: # key >= letters[mid]:
      start = mid + 1

  # since the loop is running until 'start <= end', so at the end of the while loop, 'start == end+1'
  return letters[start % n]


def main():
  print(search_next_letter(['a', 'c', 'f', 'h'], 'f'))
  print(search_next_letter(['a', 'c', 'f', 'h'], 'b'))
  print(search_next_letter(['a', 'c', 'f', 'h'], 'm'))


main()

```
# Find First and Last Position of Element in Sorted Array