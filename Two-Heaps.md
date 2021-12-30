Inserting into a sorted list is O(n). Inserting into a heap is O(log(n))

# Find the median of a number stream
The basic idea is you have a maxHeap containing the smaller half of the numbers, and a minHeap containing the larger half of the numbers. So, when you go to get the median, you just need the top of the maxHeap (if odd number of numbers), or top of both heaps for the average (for even number of nums).

The create a maxHeap, you store the negative of the number. 
```
class MedianOfAStream:

  minHeap = []
  maxHeap = []

  def insert_num(self, num):
   
    # if maxHeap is empty or num is <= largest value in maxHeap,
    # then put in maxHeap. Else, minHeap.
    if not self.maxHeap or num <= -self.maxHeap[0]:
      heappush(self.maxHeap, -num)
    else:
      heappush(self.minHeap, num)

    # If more elements in minHeap, then move smallest to maxHeap
    # elif maxHeap has two or more elements than minHeap, the move largest
    # value to maxHeap.
    if len(self.maxHeap) < len(self.minHeap):
      heappush(self.maxHeap, -heappop(self.minHeap))
    elif len(self.maxHeap) > (len(self.minHeap) + 1):
      heappush(self.minHeap, -heappop(self.maxHeap))


  def find_median(self):
    
    # If even, then return average of middle two
    if len(self.maxHeap) == len(self.minHeap):
      return (-self.maxHeap[0] + self.minHeap[0]) / 2.0
    
    return -self.maxHeap[0] / 1.0
```