Dealing with SORTED arrays or Linked Lists and need to find set of elements that fulfill certain constraints.

# Pair with Target Sum

```
def pair_with_targetsum(arr, target_sum):
  
  leftPointer = 0
  rightPointer = len(arr) - 1

  while leftPointer < rightPointer:
    currSum = arr[leftPointer] + arr[rightPointer]
    if currSum is target_sum:
      return [leftPointer, rightPointer]
    if currSum < target_sum:
      leftPointer += 1
    elif currSum > target_sum:
      rightPointer -= 1
      
  return [-1, -1]
```
# Remove Duplicates from Sorted Array in Place
Use a left pointer to point to the position for the non duplicate number. The right pointer just loops from 1 to `len(arr)`
```
def remove_duplicates(arr):

  nextNum = 1

  for i in range(1, len(arr)):

    if arr[nextNum - 1] is not arr[i]:
      arr[nextNum] = arr[i]
      nextNum += 1

  return nextNum
```
# Squaring a Sorted Array
Since the largest square can be on the left (negative) or right, we use two pointers starting from each end. While left < right, we compare the squares and put the larger one in the largest index in the output array.

```
def make_squares(arr):

  squares = [0 for _ in range(len(arr))]
  left, right = 0, len(arr) - 1
  squareIdx = len(arr) - 1

  while left < right:
    leftSquare = arr[left] * arr[left]
    rightSquare = arr[right] * arr[right]

    if leftSquare > rightSquare:
      squares[squareIdx] = leftSquare
      left += 1
    else:
      squares[squareIdx] = rightSquare
      right -= 1
      
    squareIdx -= 1
  
  return squares
```