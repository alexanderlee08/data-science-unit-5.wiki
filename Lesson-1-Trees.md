This project was a little more than interesting.  It required that I gather all the trees and return a structure that placed the elements in their correct order of left to right.  I choose to use a 2 level deep list: a list of lists.  The depth of tree then is the row of lists.  The order of the items needed to be reflected in the order of the items in the left to right for row given for items of that depth.

I ended up making two sub-functions, one to make the structure whenever the end of a branch is reached, and another to merge all the structures together when left and right tree encounter each other.

Thus, algorithm this walks through the tree by always inserting the present item at its current index, while calling the sub-trees with a depth of index + 1.  I chose to do the call this way because I wanted to be able to run the function without knowing how deep the tree is (obviously, because no len function exists for this tree structure)

When the branch is reached the tree walks back through the recursion by filling in the structure from branch up.  The final result is a tree that contains the root element at the first list, showing the same spatial structure as the thinkful diagram.

Here is the code:
```python
#to create the tree:
class Node:
    def __init__(self, val):
        self.left = None
        self.right = None
        self.val = val
        
# Establish the initial root node and children
root = Node('A')
root.left = Node('B')
root.right = Node('C')

# Add the appropriate children for ‘B’ and ‘C’
root.left.left = Node('D')
root.left.right = Node('E')
root.right.left = Node('F')
root.right.right = Node('G')

root.left.left.left = Node('H')
root.left.right.left = Node('J')
root.right.left.left = Node('L')
root.right.right.left = Node('N')
root.left.left.right = Node('I')
root.left.right.right = Node('K')
root.right.left.right = Node('M')
root.right.right.right = Node('O')


#the algorithm itself
def walk(thing, index):
    if ((thing.left != None) & (thing.right != None)):
        listy = merge_list(walk(thing.left, index + 1), walk(thing.right, index + 1))
    elif (thing.left != None):
        listy = walk(thing.left, index + 1)
    elif (thing.right != None):
        listy = walk(thing.right, index + 1)
    else:
        listy = make_list(index + 1)
    listy[index].append(thing.val)
    return listy

def make_list(index):
    listy = list()
    for i in range(index):
        listy.append(list())
    return listy

def merge_list(left, right):
    if (len(left) >= len(right)):
        select = left
        append = right
    else:
        select = right
        append = left
    
    for i in range(len(append)):
        select[i] = select[i] + append[i]
    return select

#running the code
walk(root, 0)

#result of running the code
[['A'],
 ['B', 'C'],
 ['D', 'E', 'F', 'G'],
 ['H', 'I', 'J', 'K', 'L', 'M', 'N', 'O']]
```