# Heap Sort

I found this code on Bing and adopted it to Python.

```python
import time
import random

# Set seed.
random.seed(a=100)

# Create our default list.
short_list = list(random.sample(range(1000000), 10))
long_list = list(random.sample(range(1000000), 10000))

# Start the timer.
start_time = time.time()

# Run our insertion sort.
heapsort(short_list)

# Print time to show runtime.
print("--- %s seconds ---" % (time.time() - start_time))

# Start the timer.
start_time = time.time()

# Run our insertion sort.
heapsort(long_list)

# Print time to show runtime.
print("--- %s seconds ---" % (time.time() - start_time))

# Heap Sort
class MaxHeap:
  len
  arr = []

  def __init__(self, len, arr):
      self.len = len
      self.arr = arr
# Sorting in non decreasing order


def printArray(arr):
  print(' ').join(str(i) for i in arr)


def heapsort(arr):
  N = len(arr)
  # creating a heap
  heap = createHeap(arr, N)
  # Repeating the below steps till the size of the heap is 1.
  while heap.len > 1:
      swap(heap, 0, heap.len - 1)
      heap.len -= 1
    # Replacing largest element with the last item of the heap
      heapify(heap, 0)
  return heap.arr
# creating a heap


def createHeap(arr, N):
  maxheap = MaxHeap(N, arr)
  i = (int)((maxheap.len - 2) / 2)
  while i >= 0:
      maxheap = heapify(maxheap, i)
      i -= 1
  return maxheap


def heapify(maxheap, N):
  largest = N
  left = 2 * N + 1  # index of left child
  right = 2 * N + 2  # index of right child
  if left < maxheap.len and maxheap.arr[left] > maxheap.arr[largest]:
      largest = left
  if right < maxheap.len and maxheap.arr[right] > maxheap.arr[largest]:
      largest = right
  if largest != N:
      swap(maxheap, largest, N)
      heapify(maxheap, largest)
  return maxheap


def swap(maxheap, i, j):
  temp = maxheap.arr[i]
  maxheap.arr[i] = maxheap.arr[j]
  maxheap.arr[j] = temp
```

--- 0.00010275840759277344 seconds ---
--- 0.14838409423828125 seconds ---

So Wikipedia says that a heap sort makes a heap; which is a partially ordered binary tree.

This is clever.  The very structure of the heap, and how a heap is made constitutes the time spent to sort what is random numbers.  Since the number of elements is what determines the time as N log N so the amount of time decreases by an exponential factor of the number of elements.  The scalar N suggests the hard amount of time directly dependent on the number of elements.

(There are variations but one way is to make elements placed down.  In cases where an element placed, a comparison is made to make sure that that element is smaller than its parent.  Then it swaps up that element until it can go no higher.)

The example above gives us the amount of time as a factor of thousands (1444 times to be exact), which is interesting since the number of elements is different by one thousand.  The remanding factor of 1/40 due to the increase of time by the increased 1000 numbers.  These are all rough approximations.  Let's see how the other algorithms do.

# Quick Sort

I found this code on Bing and adopted it to Python.

```python
import time
import random

# Set seed.
random.seed(a=100)

# Create our default list.
short_list = list(random.sample(range(1000000), 10))
long_list = list(random.sample(range(1000000), 10000))

# Start the timer.
start_time = time.time()

# Run our insertion sort.
quicksort(short_list, 0, len(short_list) - 1)

# Print time to show runtime.
print("--- %s seconds ---" % (time.time() - start_time))

# Start the timer.
start_time = time.time()

# Run our insertion sort.
quicksort(long_list, 0, len(long_list) - 1)

# Print time to show runtime.
print("--- %s seconds ---" % (time.time() - start_time))

# Quick Sort

def quicksort(arr, i, j):
  if i < j:
    pos = partition(arr, i, j)
    quicksort(arr, i, pos - 1)
    quicksort(arr, pos + 1, j)


def partition(arr, i, j):
  pivot = arr[j]
  small = i - 1
  for k in range(i, j):
    if arr[k] <= pivot:
      small += 1
      swap(arr, k, small)

  swap(arr, j, small + 1)
  #print "Pivot = " + str(arr[small + 1])
  #printArray(arr)
  return small + 1


def swap(arr, i, j):
  arr[i], arr[j] = arr[j], arr[i]
```

The results are 

--- 0.00014495849609375 seconds ---
--- 0.05472111701965332 seconds ---

This algorithm did much better, since it did not have to waste all that time making heaps.  Instead, it divides the problem arbitrarily, perhaps statistically often picking the mean of the group.  With this, it often performs better than heap and selection, says Wikipedia.  That makes sense, since the larger array did not take too much longer, only 390 times more.

Quick sort is good because it always elements in relation to the last element's value.  When that last element's value is reached, then that element is placed and the result is performed on the last part of the list before performing the same finally on all elements above the placed element.

This sort is faster than heap since in the heap creation there are unnecessary swaps, mainly for all the swaps which did not operate on the value ended up at the root of the heap.

We see in a comparison between heap and quick that there are plenty of swaps.

# Selection Sort

I found this code on Bing and adopted it to Python.

```python
import time
import random

# Set seed.
random.seed(a=100)

# Create our default list.
short_list = list(random.sample(range(1000000), 10))
long_list = list(random.sample(range(1000000), 10000))

# Start the timer.
start_time = time.time()

# Run our insertion sort.
selectionsort(short_list)

# Print time to show runtime.
print("--- %s seconds ---" % (time.time() - start_time))

# Start the timer.
start_time = time.time()

# Run our insertion sort.
selectionsort(long_list)

# Print time to show runtime.
print("--- %s seconds ---" % (time.time() - start_time))

# selection sort

def selectionsort(arr):
  N = len(arr)
  for i in range(0, N):
    small = arr[i]
    pos = i
    for j in range(i + 1, N):
      if arr[j] < small:
        small = arr[j]
        pos = j
    temp = arr[pos]
    arr[pos] = arr[i]
    arr[i] = temp
```
The results are

--- 0.00015687942504882812 seconds ---
--- 3.3882176876068115 seconds ---

I learned about this sort in school as the bubble sort since the highest (or lowest) values "bubble" to the top.  This sorting is very bad since there are lots of unnecessary comparisons.  In fact, there are geometrically, a square more comparisons as the average element is compared with the average number of times.  So it's not terribly surprising that the longer list at 1000 more elements is 22588 times slower.