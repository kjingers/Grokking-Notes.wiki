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