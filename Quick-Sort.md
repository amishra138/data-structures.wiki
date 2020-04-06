## Overview
Quick Sort is also based on the concept of Divide and Conquer, just like merge sort. But in quick sort all the heavy lifting(major work) is done while **dividing** the array into sub-arrays, while in case of merge sort, all the real work happens during **merging** the sub-arrays. In case of quick sort, the combine step does absolutely nothing.

It is also called partition-exchange sort. This algorithm divides the list into three main parts:

* Elements less than the Pivot element
* Pivot element(Central element)
* Elements greater than the pivot element

**Pivot** element can be any element from the array, it can be the first element, the last element or any random element. In this tutorial, we will take the rightmost element or the last element as pivot.

## How Quick Sorting Works?
Below are the steps involved in quick sort algorithms:

* After selecting an element as **pivot**, which is the last index of the array in our case, we divide the array for the first time.
* In quick sort, we call this **partitioning**. Is it not simple breaking down of array into 2 sub-arrays, but in case of partitioning, the array elements are so positioned that all the elements smaller than the **pivot** will be on left side of the pivot and all the elements greater than the pivot will be on the right side of it.
* And the **pivot** element will be at its final **sorted** position.
* The elements to the left and right, may not be sorted.
* Then we pick sub-arrays, elements on the left of the **pivot** and elements on the right of **pivot**, and we perform **partitioning** on them by choosing a **pivot** in the sub-arrays.

**Note: Quick sort is recursive type algorithm**