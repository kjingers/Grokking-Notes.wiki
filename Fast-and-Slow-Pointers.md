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