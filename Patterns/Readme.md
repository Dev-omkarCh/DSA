# Two Pointers

`Array` `String` `linked list`

- Reduces `O(n^2) -> O(n)`
- [Reference](https://bytebytego.com/courses/coding-patterns/two-pointers/introduction-to-two-pointers?fpr=javarevisited)

## What is Two Pointers Pattern

As the name implies, a two-pointer pattern refers to an algorithm that utilizes two pointers. But what is a pointer? It's a variable that represents an index or position within a data structure, like an array or linked list. Many algorithms just use a single pointer to attain or keep track of a single element:

![1770572159869](image/Readme/1770572159869.png)

Introducing a second pointer opens a new world of possibilities. Most importantly, we can now make comparisons. With pointers at two different positions, we can compare the elements at those positions and make decisions based on the comparison:

![1770572192133](image/Readme/1770572192133.png)

In many cases, such comparisons are made using two nested for-loops, which takes 
O(n^2) time, where n denotes the length of the data structure. In the code snippet below, i and j are two pointers used to compare every two elements of an array:

```java
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        compare(nums[i], nums[j])
    }
}
```

Often, this approach does not take advantage of predictable dynamics that might exist in a data structure. An example of a data structure with predictable dynamics is a sorted array: when we move a pointer in a sorted array, we can predict whether the value being moved to is greater or smaller. For example, moving a pointer to the right in an ascending array guarantees we're moving to a value greater than or equal to the current one:

![1770572300306](image/Readme/1770572300306.png)

As you can see, data structures with predictable dynamics let us move pointers in a logical way. Taking advantage of this predictability can lead to improved time and space complexity, which we will illustrate with real interview problems in this chapter.


## Two-pointer Strategies

Two-pointer algorithms usually take only 
O(n) time by eliminating the need for nested for-loops. There are three main strategies for using two pointers.

### Inward traversal
This approach has pointers starting at opposite ends of the data structure and moving inward toward each other:

**Start Positions**

![1770572573125](image/Readme/1770572573125.png)

<br>

**End Positions**

![1770572443662](image/Readme/1770572443662.png)

The pointers move toward the center, adjusting their positions based on comparisons, until 
- A certain condition is met, Or 
- They meet/cross each other. 

This is ideal for problems where we need to compare elements from different ends of a data structure.

### Unidirectional traversal
In this approach, both pointers start at the same end of the data structure (usually the beginning) and move in the same direction:

![1770572839983](image/Readme/1770572839983.png)

![1770572453959](image/Readme/1770572453959.png)

These pointers generally serve two different but supplementary purposes. 

A common application of this is when we want one pointer to find information (usually the right pointer) and another to keep track of information (usually the left pointer).

### Staged traversal
In this approach, we traverse with one pointer, and when it lands on an element that meets a certain condition, we traverse with the second pointer:

![1770572470542](image/Readme/1770572470542.png)

Similar to unidirectional traversal, both pointers serve different purposes. 

Here, the first pointer is used to search for something, and once found, a second pointer finds additional information concerning the value at the first pointer.

## When To Use Two Pointers?

A two-pointer algorithm usually requires a linear data structure, such as an `array` or `linked list`. Otherwise, an indication that a problem can be solved using the two-pointer algorithm, is when the input follows a predictable dynamic, such as a sorted array.

- Predictable dynamics can take many forms. Take, for instance, a palindromic string. Its symmetrical pattern allows us to logically move two pointers toward the center.

- Another potential indicator that a problem can be solved using two pointers is if the problem asks for a pair of values or a result that can be generated from two values.

## Real-world Example
### Garbage collection algorithms: 
In memory compaction – which is a key part of garbage collection.

the goal is to free up contiguous memory space by eliminating gaps left by deallocated (aka dead) objects. A two-pointer technique helps achieve this efficiently

A `scan` pointer traverses the heap to identify live objects, while a `free` pointer keeps track of the next available space to where live objects should be relocated.

As the `scan` pointer moves, it skips over dead objects and shifts live objects to the position indicated by the `free` pointer, compacting the memory by grouping all live objects together and freeing up continuous blocks of memory.

![1770573684705](image/Readme/1770573684705.png)

## Summary table

| Pattern | Start Positions | Move Rule | Use Case
| --- | --- | --- | --- |
| `Opposite` | 0 & n-1 | left++ or right-- | Sorted pairs, Palindromes 
| `Fast/Slow` | 0 & 0 |slow+1, fast+2 | Cycles, Finding Middle
| `Sliding` | 0 & 0  |Expand R, Shrink L | Subarrays, Substrings |

