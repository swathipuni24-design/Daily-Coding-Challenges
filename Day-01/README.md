Problem Name: Symmetric Tree
Platform: LeetCode
Difficulty: Easy

Approach:
Use recursion to compare the left and right subtrees as mirror images.

If both nodes are null, return true.
If one node is null and the other is not, return false.
Check if both node values are equal.
Recursively compare:
Left child of the first node with the right child of the second node.
Right child of the first node with the left child of the second node.
The tree is symmetric only if all corresponding mirrored nodes match.

Time Complexity: O(n)

Each node is visited exactly once.

Space Complexity: O(h)

h is the height of the tree due to the recursion stack.
Worst case (skewed tree): O(n)
Balanced tree: O(log n)
