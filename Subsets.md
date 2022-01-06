This pattern handles permutations and combinations of a given set of elements.
# Subsets
Start with an empty list in the output subsets. Then, for each item in the input list, append the item to the existing items in subsets.
## Time complexity
Since, in each step, the number of subsets doubles as we add each element to all the existing subsets, therefore, we will have a total of O(2^N) subsets, where ‘N’ is the total number of elements in the input set. And since we construct a new subset from an existing set, therefore, the time complexity of the above algorithm will be O(N*2^N).

## Space complexity
All the additional space used by our algorithm is for the output list. Since we will have a total of O(2^N) subsets, and each subset can take up to O(N) space, therefore, the space complexity of our algorithm will be O(N*2^N).

```
def find_subsets(nums):
  subsets = []
  # Start with empty set
  subsets.append([])

  for currentNum in nums:
    n = len(subsets)
    # For Each subset, append the currentNum
    for i in range(n):

      # Calling list() on the list does a copy, 
      # rather than just copying the reference
      set1 = list(subsets[i])

      set1.append(currentNum)
      subsets.append(set1)

  return subsets


def main():

  print("Here is the list of subsets: " + str(find_subsets([1, 3])))
  print("Here is the list of subsets: " + str(find_subsets([1, 5, 3])))


main()

```
# Subsets with Duplicates
Similar to above. The main difference is that we need to check if the current number is the same as the previous number. If so, then we only want to add the current number to the subsets that were added last iteration. We do this by maintaining a `startIdx` and `endIdx` which is the indexes of `subsets` that we add to. If we have a duplicate num, then we set `startIdx = endIdx + 1`, since `endIdx` is pointing to the last subset prior to the added subsets last iteration.

Same Complexity as above.
```
def find_subsets(nums):
  subsets = []
  subsets.append([])
  # Sort Input list, so duplicates are next to each other
  nums.sort()
  # Start and End Indexes keep track which subsets we will append to
  # for a given num
  startIdx, endIdx = 0, 0
  for i in range(len(nums)):
    startIdx = 0

    # If current num is the same as previous, then we only want to
    # append the current num to the subsets we added last iteration.
    # So, if duplicate, change startIdx to be one after endIdx
    if i > 0 and nums[i] == nums[i-1]:
      startIdx = endIdx + 1

    # Now that startIdx is set, we update endIdx to point to the current
    # last subset (before appending current num)
    endIdx = len(subsets) - 1
    for j in range(startIdx, endIdx + 1):

      set1 = list(subsets[j])
      set1.append(nums[i])
      subsets.append(set1)
    
  return subsets


def main():

  print("Here is the list of subsets: " + str(find_subsets([1, 3, 3])))
  print("Here is the list of subsets: " + str(find_subsets([1, 5, 3, 3])))

main()
```