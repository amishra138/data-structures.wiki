## Overview
Heap sort is a comparison based sorting technique based on Binary Heap data structure. Heap sort involves building a **Heap** data structure from the given array and then utilizing the Heap to sort the array.

You must be wondering, how converting an array of numbers into a heap data structure will help in sorting the array. To understand this, let's start by understanding what is a Heap.

## What is a Heap ? 
Heap is a special tree-based data structure, that satisfies the following special heap properties:

* **Shape Property:** Heap data structure is always a Complete Binary Tree, which means all levels of the tree are fully filled.

![Heap Tree](https://www.studytonight.com/data-structures/images/heap-binary-tree-example.png)

* **Heap Property:** All nodes are either **greater than or equal to** or **less than or equal to** each of its children. If the parent nodes are greater than their child nodes, heap is called a **Max-Heap** , and if the parent nodes are smaller than their child nodes, heap is called **Min-Heap.**

![shape](https://www.studytonight.com/data-structures/images/heap-property-example.png)

## How Heap Sort Works?
Heap sort algorithm is divided into two basic parts:

* Creating a Heap of the unsorted list/array.
* Then a sorted array is created by repeatedly removing the largest/smallest element from the heap, and inserting it into the array. The heap is reconstructed after each removal.

Initially on receiving an unsorted list, the first step in heap sort is to create a Heap data structure(Max-Heap or Min-Heap). Once heap is built, the first element of the Heap is either largest or smallest(depending upon Max-Heap or Min-Heap), so we put the first element of the heap in our array. Then we again make heap using the remaining elements, to again pick the first element of the heap and put it into the array. We keep on doing the same repeatedly untill we have the complete sorted list in our array.

## Complexity Analysis of Heap Sort

Worst Case Time Complexity: O(n*log n)

Best Case Time Complexity: O(n*log n)

Average Time Complexity: O(n*log n)

Space Complexity : O(1)

  * Heap sort is not a Stable sort, and requires a constant space for sorting a list.
  * Heap Sort is very fast and is widely used for sorting.