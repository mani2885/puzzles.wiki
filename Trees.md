### Class for Tree Node:
```# 
class Node:
	def __init__(self,value,parent=None,leftchild=None,rightchild=None):
		self.value = value
		self.parent = parent
		self.leftchild = leftchild
		self.rightchild = rightchild

	def hasleftchild(self):
		if self.leftchild != None:
			return True
		return False

	def hasrightchild(self):
		if self.rightchild != None:
			return True
		return False

```
### Class for Binary Search Tree (BST)
```
class BST:
	def __init__(self):
		self.root = None
		self.size = 0

	def _add(self,currnode,value):
		if value <= currnode.value:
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