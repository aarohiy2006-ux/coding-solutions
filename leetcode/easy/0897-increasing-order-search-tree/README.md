# Increasing Order Search Tree

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given the `root` of a binary search tree, rearrange the tree in  **in-order**  so that the leftmost node in the tree is now the root of the tree, and every node has no left child and only one right child.

 

 **Example 1:** 

```
Input: root = [5,3,6,2,4,null,8,1,null,null,null,7,9]
Output: [1,null,2,null,3,null,4,null,5,null,6,null,7,null,8,null,9]

```

 **Example 2:** 

```
Input: root = [5,1,7]
Output: [1,null,5,null,7]

```

 

 **Constraints:** 

- The number of nodes in the given tree will be in the range [1, 100].
- 0 <= Node.val <= 1000

## Solution

**Language:** Java  
**Runtime:** 0 ms (beats 100.00%)  
**Memory:** 42.8 MB (beats 11.36%)  
**Submitted:** 2026-12-14T17:30:32.320Z  

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    TreeNode current;

    public TreeNode increasingBST(TreeNode root) {
        TreeNode dummy = new TreeNode(0);
        current = dummy;

        inorder(root);

        return dummy.right;
    }

    void inorder(TreeNode root) {
        if(root == null) {
            return;
        }

        inorder(root.left);

        root.left = null;
        current.right = root;
        current = root;

        inorder(root.right);
    }
}
```

---

[View on LeetCode](https://leetcode.com/problems/increasing-order-search-tree/)