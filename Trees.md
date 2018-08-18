## Binary Search Trees
A BST is a binary tree where nodes are ordered in the following way:
* each node contains one key (also known as data)
* the keys in the left subtree are less then the key in its parent node, in short L < P;
* the keys in the right subtree are greater the key in its parent node, in short P < R;
* duplicate keys are not allowed.

### Class for Tree Node:
```
class Node:
	def __init__(self,value,parent=None,leftchild=None,rightchild=None):
		self.value = value
		self.parent = parent
		self.leftchild = leftchild
		self.rightchild = rightchild

	def hasleftchild(self):
		return (self.leftchild != None)

	def hasrightchild(self):
		return (self.rightchild != None)

```
### Class for Binary Search Tree (BST)
```
class BST:
	def __init__(self):
		self.root = None
		self.size = 0

	def _add(self,currnode,value):
		if value < currnode.value:
			if currnode.hasleftchild():
				self._add(currnode.leftchild,value)
			else:
				currnode.leftchild = Node(value)
				self.size = self.size + 1
		else:
			if currnode.hasrightchild():
				self._add(currnode.rightchild,value)
			else:
				currnode.rightchild = Node(value)
				self.size = self.size + 1

	def add(self, value):
		if self.root == None:
			self.root = Node(value)
			self.size = self.size + 1
		else:
			self._add(self.root,value)
	

```

### Adding a node to BST
```
			
if __name__ == "__main__":
	b = BST()
	#http://btechsmartclass.com/DS/images/BST%20Example.png
	nums = [25, 20, 36, 10, 22, 30, 40, 5, 12, 28, 38, 48, 1, 8, 15, 45, 50]
	for k in nums:
		b.add(k)


```

The BST tree after the above operation will be:
![](http://btechsmartclass.com/DS/images/BST%20Example.png)

### Given a tree, is it a BST?
Before we attempt to answer this question, let us first look at what property distinguishes a BST from a non-BST. Take any subtree in the BST and we find that the root node is >= left node and root node is < right node. We can use this property to check if a tree is BST or not:

```
	def _isBST(self, node):
		if node is None:
			return True
		if node.hasleftchild():
			if node.value < node.leftchild.value:
				return False
		if node.hasrightchild():
			if node.value > node.rightchild.value:
				return False
		return self._isBST(node.leftchild) and self._isBST(node.rightchild)
	
	def isBST(self):
		return self._isBST(self.root)

```



If we traverse the tree in the order mentioned below, we end up visiting the nodes in increasing order. 

Until all nodes are traversed −
* Step 1 − Recursively traverse left subtree.
* Step 2 − Visit root node.
* Step 3 − Recursively traverse right subtree.

Such a traversal is called In-Order traversal. The corresponding code is:
```
def _inOrder(self,node):
	if (node is None):
		return
	else:
		self._inOrder(node.leftchild) 
		print(node.value, end=' ')
		self._inOrder(node.rightchild)

def inOrder(self):
	self._inOrder(self.root)			
```