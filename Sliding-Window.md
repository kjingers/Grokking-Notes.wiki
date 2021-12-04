# Average of all contiguous sub-arrays of size K (intro)

```
def find_averages_of_subarrays(K, arr):
  result = []
  windowSum, windowStart = 0.0, 0
  for windowEnd in range(len(arr)):
    windowSum += arr[windowEnd]  # add the next element
    # slide the window, we don't need to slide if we've not hit the required window size of 'k'
    if windowEnd >= K - 1:
      result.append(windowSum / K)  # calculate the average
      windowSum -= arr[windowStart]  # subtract the element going out
      windowStart += 1  # slide the window ahead

  return result
```

# Maximum Sum Subarray of size K
```
def max_sub_array_of_size_k(k, arr):

  if arr is None:
    return None

  globalMax = float('-inf')

  windowStart = 0
  windowSum = 0

  # Iterate right pointer
  for end in range(len(arr)):

    windowSum += arr[end]

    # If window is now the size of k...
    if end >= k - 1:
      globalMax = max(windowSum, globalMax)
      windowSum -= arr[windowStart]
      windowStart += 1
  
  return globalMax
```

# Smallest Subarray with a given sum
```
import math

def smallest_subarray_with_given_sum(s, arr):
  windowStart= 0
  minSubarray = math.inf
  windowSum = 0

  for windowEnd in range(len(arr)):
    windowSum += arr[windowEnd]

    while windowSum >= s:
      minSubarray = min(minSubarray, (windowEnd - windowStart + 1))
      windowSum -= arr[windowStart]
      windowStart += 1

    if minSubarray is 1:
      return 1

  if minSubarray is math.inf:
    return 0

  return minSubarray
```
