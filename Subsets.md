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