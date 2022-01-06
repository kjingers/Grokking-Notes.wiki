This pattern handles permutations and combinations of a given set of elements.
# Subsets
Start with an empty list in the output subsets. Then, for each item in the input list, append the item to the existing items in subsets.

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