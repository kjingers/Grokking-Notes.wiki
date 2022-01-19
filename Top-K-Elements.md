# Top K Numbers
Uses heap. Time complexity is `N*log(k)`. So better than sorting.
```
from heapq import *


def find_k_largest_numbers(nums, k):

  minHeap = []

  # First, Insert k elements to the heap
  for i in range(k):
    heappush(minHeap, nums[i])

  # Loop through the rest of the array.
  # If larger than root, then pop root and insert new num
  for i in range(k, len(nums)):
    if nums[i] > minHeap[0]:
      heappop(minHeap)
      heappush(minHeap, nums[i])

  return list(minHeap)


def main():

  print("Here are the top K numbers: " +
        str(find_k_largest_numbers([3, 1, 5, 12, 2, 11], 3)))

  print("Here are the top K numbers: " +
        str(find_k_largest_numbers([5, 12, 11, -1, 12], 3)))


main()

```
# Kth Smallest Number
Very similar to above
```
from heapq import *

def find_Kth_smallest_number(nums, k):

      maxHeap = []

      # Add K elements to maxHeap
      for i in range(k):
            heappush(maxHeap, -nums[i])


      # Loop through rest of array
      # if smaller than root, pop root and insert
      for i in range(k, len(nums)):
            if nums[i] < -maxHeap[0]:
                  heappop(maxHeap)
                  heappush(maxHeap, -nums[i])


      # Root of maxHeap will be the kth smallest Number
      return -maxHeap[0]


def main():

  print("Kth smallest number is: " +
        str(find_Kth_smallest_number([1, 5, 12, 2, 11, 5], 3)))

  # since there are two 5s in the input array, our 3rd and 4th smallest numbers should be a '5'
  print("Kth smallest number is: " +
        str(find_Kth_smallest_number([1, 5, 12, 2, 11, 5], 4)))

  print("Kth smallest number is: " +
        str(find_Kth_smallest_number([5, 12, 11, -1, 12], 3)))


main()

```
# K Closest Points to Origin
Very similar to above. We define a Point class with a __lt__ function for the Max Heap.

We could probably use a tuple where (distance, point) if not given Point class
```
from heapq import *

def find_Kth_smallest_number(nums, k):

      maxHeap = []

      # Add K elements to maxHeap
      for i in range(k):
            heappush(maxHeap, -nums[i])


      # Loop through rest of array
      # if smaller than root, pop root and insert
      for i in range(k, len(nums)):
            if nums[i] < -maxHeap[0]:
                  heappop(maxHeap)
                  heappush(maxHeap, -nums[i])


      # Root of maxHeap will be the kth smallest Number
      return -maxHeap[0]


def main():

  print("Kth smallest number is: " +
        str(find_Kth_smallest_number([1, 5, 12, 2, 11, 5], 3)))

  # since there are two 5s in the input array, our 3rd and 4th smallest numbers should be a '5'
  print("Kth smallest number is: " +
        str(find_Kth_smallest_number([1, 5, 12, 2, 11, 5], 4)))

  print("Kth smallest number is: " +
        str(find_Kth_smallest_number([5, 12, 11, -1, 12], 3)))


main()

```
# Connect n Ropes with Minimum Cost
```
from heapq import *

def minimum_cost_to_connect_ropes(ropeLengths):
  minHeap = []
  result = 0
  
  # First Add all ropes to Min Heap
  for i in range(len(ropeLengths)):
    heappush(minHeap, ropeLengths[i])

  # Connect Ropes Until we only have one rope left
  # Always want to connect the two ropes with the shortest lengths
  while len(minHeap) > 1:
    temp = heappop(minHeap) + heappop(minHeap)
    result += temp
    heappush(minHeap, temp)



  return result


def main():

  print("Minimum cost to connect ropes: " +
          str(minimum_cost_to_connect_ropes([1, 3, 11, 5])))
  print("Minimum cost to connect ropes: " +
        str(minimum_cost_to_connect_ropes([3, 4, 5, 6])))
  print("Minimum cost to connect ropes: " +
        str(minimum_cost_to_connect_ropes([1, 3, 11, 5, 2])))


main()


```
# Top K Frequent Numbers
```
from collections import Counter
from heapq import *

def find_k_frequent_numbers(nums, k):
  minHeap = []
  result = []

  # Create Dict that maps nums to counts
  freqs = Counter(nums)

  for num, count in freqs.items():
    heappush(minHeap, (count, num))
    if len(minHeap) > k:
      heappop(minHeap)
  
  while minHeap:
    result.append(heappop(minHeap)[1])

  return result


def main():

  print("Here are the K frequent numbers: " +
        str(find_k_frequent_numbers([1, 3, 5, 12, 11, 12, 11], 2)))

  print("Here are the K frequent numbers: " +
        str(find_k_frequent_numbers([5, 12, 11, 3, 11], 2)))


main()
```
# Sort Characters By Frequency
```
from heapq import *
from collections import Counter

def sort_character_by_frequency(str):

  maxHeap = []
  result = []

  # Create a hash map of char -> count
  counts = Counter(str)

  # Add all distinct characters and counts to maxHeap
  for char, count in counts.items():
    heappush(maxHeap, (-count, char))

  # Pop one distinct character at a time from maxHeap
  while maxHeap:
    count, char = heappop(maxHeap)
    # Add character "count" times to result string
    for i in range(-count):
      result.append(char)




  return ''.join(result)


def main():

  print("String after sorting characters by frequency: " +
        sort_character_by_frequency("Programming"))
  print("String after sorting characters by frequency: " +
        sort_character_by_frequency("abcbab"))


main()

```
# Kth Largest Number in a Stream
```
from heapq import *

class KthLargestNumberInStream:

  def __init__(self, nums, k):
    self.k = k
    self.minHeap = []
    for num in nums:
      self.add(num)

  def add(self, num):

    heappush(self.minHeap, num)

    if len(self.minHeap) > self.k:
      heappop(self.minHeap)

    return self.minHeap[0]


def main():

  kthLargestNumber = KthLargestNumberInStream([3, 1, 5, 12, 2, 11], 4)
  print("4th largest number is: " + str(kthLargestNumber.add(6)))
  print("4th largest number is: " + str(kthLargestNumber.add(13)))
  print("4th largest number is: " + str(kthLargestNumber.add(4)))


main()


```