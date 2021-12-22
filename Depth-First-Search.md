# Binary Tree Path Sum
DFS using recursion. 
```
def has_path(root, sum):

  # Return is root is False (when child doesn't exist)
  if root is None:
    return False

  # If leaf node and total sum = travesed sum, return True
  if root.val == sum and root.left is None and root.right is None:
    return True

  # Recursively Call function for left, then Right children
  # Pass in Sum - root.val
  return has_path(root.left, sum - root.val) or has_path(root.right, sum - root.val)
```
# All Paths for a Sum
Lie above, we use a recursion for our DFS. But for this one, we don't return True when we get a valid path. Instead, we add the path to the `allPaths` list.
I used a stack to keep track of the current Path. After each node is processed and performs the recusive call on its children, we pop that node's value from the stack.

Time Complexity for this is actually O(n*log(n)). We visit each node which is O(n), and for each leaf, we potentially need to copy the path, which is O(logN) - (this is the maximum number of nodes in a path)

```
def find_paths(root, sum):
  allPaths = []
  currentPath = deque()
  find_paths_recursive(root, sum, currentPath, allPaths)
  
  return allPaths

def find_paths_recursive(root, requiredSum, currentPath, allPaths):

  if root is None:
    return
  
  currentPath.append(root.val)

  if root.val == requiredSum and root.left is None and root.right is None:
    allPaths.append(list(currentPath))
  else:
    find_paths_recursive(root.left, requiredSum - root.val, currentPath, allPaths)
    find_paths_recursive(root.right, requiredSum - root.val, currentPath, allPaths)
  
  currentPath.pop()
```
# Sum of Path Numbers
Recursive function adds to the path sum. If the node is a leaf, then return the pathSum to that point, else, continue with the left then right child.
```
def find_sum_of_path_numbers(root):
  
  if root is None:
    return None
  
 
  return find_sum_of_path_numbers_recursive(root, 0)


def find_sum_of_path_numbers_recursive(root, pathSum):

  if root is None:
    return 0

  pathSum = (pathSum * 10) + root.val

  # If this is a leaf node, then return the sum of the path
  if root.left is None and root.right is None:
    return pathSum

  # If not leaf, then call recursively on left and right
  return find_sum_of_path_numbers_recursive(root.left, pathSum) + find_sum_of_path_numbers_recursive(root.right, pathSum)
```
# Path With Given Sequence
Just keep track of index of sequence array
```
def find_path(root, sequence):
  
  return find_path_recursive(root, sequence, 0)

def find_path_recursive(root, sequence, index):

  if root is None:
    return False

  # If our index is beyond the length of the sequence, or the current node.val
  # Does not match the next number in the sequence
  if root.val != sequence[index] or (index >= len(sequence)):
    return False

  # If leaf node and this node matches the last element of the list
  if root.left is None and root.right is None and (len(sequence) - 1) == index:
    return True
  
  return find_path_recursive(root.left, sequence, index + 1) or find_path_recursive(root.right, sequence, index + 1)

```