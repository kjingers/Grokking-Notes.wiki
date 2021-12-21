# Binary Tree Level Order Traversal
```
def traverse(root):

  if root is None:
    return []

  result = []
  queue = deque()

  queue.append(root)

  while len(queue) > 0:
    levelSize = len(queue)
    level = []

    for _ in range(levelSize):
      node = queue.popleft()
      level.append(node.val)

      if node.left:
        queue.append(node.left)

      if node.right:
        queue.append(node.right)
    
    result.append(level)

  return result
```