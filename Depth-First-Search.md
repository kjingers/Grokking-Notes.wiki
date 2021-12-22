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