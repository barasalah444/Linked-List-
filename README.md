# Linked-List-

# Merge Two Sorted Lists

An efficient Python implementation to merge two sorted linked lists into a single sorted linked list.

## Overview

The solution uses a dummy head node and an iterative approach to compare elements from both lists, appending the smaller value to the new list until all elements are merged.

## Features

- **Optimal Merging**: Merges lists in a single pass.
- **In-Place Pointer Manipulation**: Does not create new nodes; rewires existing pointers to conserve memory.

## Complexity Analysis

- **Time Complexity**: O(N + M), where N and M are the lengths of the two linked lists.
- **Space Complexity**: O(1), as the merge is done in-place using a dummy node.



