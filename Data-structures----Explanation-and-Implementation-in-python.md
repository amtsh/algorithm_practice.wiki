# DATA STRUCTURES
## Linked List

#### What is linked list?

Linkedlist is a sequential data structure (order matters) similar to an array.<br>
A linked list is a dynamic data structure where it can shrink or grow in size dynamically, unlike an array where the memory allocation has to be done when it is created.

A linkedlist consists of series of nodes, where each node contains some data and the address of the next node, the starting point is called `head`, whereas the end node points to `null`.

#### Why use linked list?

The benefit of using linked list is good memory management. 
When we need an array to store 10 elements then a contiguous block of 10 bytes memory needs to be allocated. Whereas for linkedlist, we dont need single block of 10bytes memory. One byte could live somewhere, while the next byte could be stored in another place in memory altogether.

#### When to use linked list?

Use linkedlist if need to add/remove elements in beginning, since it takes O(1) constant time or if the size is changing frequently.
Linkedlist can store data of different size and type, whereas array can store elements of same datatype.

#### Disadvantages

Wastes memory because of references.
Random access of elements in linkedlist is not efficient as it takes O(n) time unlike arrays where randomly access an element is O(1) constant time.

#### Types of Linked list

- Singly linkedlist
Each node knows only where its next neighbour lives, hence can be only traversed in one direction.
- Doubly linkedlist
Each node knows where its previous and next neighbor lives, hence can traverse in both direction.
- Circular linkedlist
A linkedlist where the end node points to the head node instead of null.

#### Python implementation

Operations
add(element) 
- at beginning : O(1)
- at end : O(n)

remove(element)
- at beginning : O(1)
- at end : O(n)

traverse() - O(n)
access() - O(n)

```
class Node:
  def __init__(self, initdata):
    self.data = initdata
    self.next = None

class LinkedList:
  def __init__(self):
    self.head = None

  def add(self, data):
    new_node = Node(data)

    if self.head is None:
      self.head = new_node
    else:
      current = self.head
      while current.next is not None:
        current = current.next

      current.next = new_node

  def remove(self, element):
    current = self.head

    if current.data == element:
      self.head = current.next
      current.next = None
    else:
      while current.next is not None:
        if current.next.data == element:
          current.next = current.next.next
        else:
          current = current.next

  def traverse(self):
    current = self.head

    while current is not None:
      print(current.data)
      current = current.next

def main():
  l = LinkedList()
  l.add(1)
  l.add(2)
  l.add(3)
  l.traverse()

if __name__ == '__main__':
  main()
```

---

## Binary Search Tree

#### What is binary search tree?
A binary search tree (BST) is a binary tree where it satisfies the restriction that the key in any node is larger than the keys in all nodes in that node's left subtree and smaller than the keys in all nodes in that node's right subtree.

A binary tree is a data structure where each node has not more than 2 children.

#### Why to use binary search tree?

#### Python implementation

### Check if a binary tree is a binary search tree.

Approach : Do inorder traversal of the tree, and store the values in array. If the array is sorted then it is a BST. Time complexity => O(n) as each node is visited only once. Space complexity => O(n) because of the array.

---

## GRAPHS

**Representation of Graphs**
1. Edge list
2. Adjacency list
3. Adjacency matrix
4. Node class with label, and neighbors

**Traversing a graph**
### Breadth first search (BFS): 
Breadth-first search (BFS) is a method for exploring a tree or graph. In a BFS, you first explore all the nodes one step away, then all the nodes two steps away, etc.
Breadth-first search is like throwing a stone in the centre of a pond. The nodes you explore "ripple out" from the starting point.

### Depth first search (BFS): 
Depth-first search (DFS) is a method for exploring a tree or graph. In a DFS, you go as deep as possible down one path before backing up and trying a different one.



# ALGORITHMS

## Bubble sorting

Bubble Sort is the simplest sorting algorithm that works by repeatedly swapping the adjacent elements if they are in wrong order. The heavier elements sink to the bottom (end) of the list in each pass and the lighter elements bubble up to top (front) of list.
The algorithm is slow for most cases but can be practical if the input is in mostly sorted order with some out-of-order elements.

#### Python implementation
```
def bubble_sort(A):
  swapped = True
  j = len(A)
  while j > 0 and swapped:
    swapped = False
    for i in range(0, j-1):
      if A[i] > A[i+1]:
        A[i], A[i+1] = A[i+1], A[i]
        swapped = True
    j -= 1
  return A
```