Welcome to the LCA-in-BST---Java wiki!


@Author : Giruba Beulah SE

Binary Search Tree has an order property where all values to the left of root are less than it while those on the right are greater than it.

Therefore, given two values, whose lowest common ancestor is to be found, we utilize this order property for our gain.

If both the values are greater than the root, then lowest common ancestor of the two values should lie in the right.

If both the values are lesser than the root, then the lowest common ancestor should be in the left.

If one of the values is less than root while the other is greater than root, this means, one value is present in the left
side while the other is present in the right.
This means, only the root can be their lowest common ancestor.