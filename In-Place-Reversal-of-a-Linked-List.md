# Reverse a Linked List
```
def reverse(head):
  
  prev = None

  while head:
    next = head.next
    head.next = prev
    prev = head
    head = next
  return prev
```