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
# Reverse Level Order Traversal
Same as above. Only differences is that result will be a `deque()`, and for each level, we will `appendleft` to the result.
```
def traverse(root):
  result = deque()
  
  queue = deque()

  if root is None:
    return

  queue.append(root)

  while queue:
    currentSize = len(queue)
    currentLevel = []
    for _ in range(currentSize):
      temp = queue.popleft()
      currentLevel.append(temp.val)
      if temp.left is not None:
        queue.append(temp.left)
      if temp.right is not None:
        queue.append(temp.right)
        
    result.appendleft(currentLevel)

  return result
```