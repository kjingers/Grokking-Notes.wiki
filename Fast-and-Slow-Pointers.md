# Cycle in Linked List
Easy
```
class Node:
  def __init__(self, value, next=None):
    self.value = value
    self.next = next


def has_cycle(head):

  slow = head.next
  fast = head.next.next

  while True:

    if slow is None or fast is None:
      return False

    if slow.value == fast.value:
      return True

    slow = slow.next
    fast = fast.next.next
```
To get the length of a cycle, first find the node where the pointers meet as above. Save that node. Then keep going next while iterating a counter until you reach that same node again.
```
class Node:
  def __init__(self, value, next=None):
    self.value = value
    self.next = next


def find_cycle_length(head):
  slow, fast = head, head
  while fast is not None and fast.next is not None:
    fast = fast.next.next
    slow = slow.next
    if slow == fast:  # found the cycle
      return calculate_cycle_length(slow)

  return 0


def calculate_cycle_length(slow):
  current = slow
  cycle_length = 0
  while True:
    current = current.next
    cycle_length += 1
    if current == slow:
      break
  return cycle_length
```