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

## Complexity Analysis of Quick Sort

For an array, in which **partitioning** leads to unbalanced sub-arrays, to an extent where on the left side there are no elements, with all the elements greater than the **pivot**, hence on the right side.

And if keep on getting unbalanced sub-arrays, then the running time is the worst case, which is O(n2)

Where as if **partitioning** leads to almost equal sub-arrays, then the running time is the best, with time complexity as **O(n*log n)**.

Worst Case Time Complexity [ Big-O ]: **O(n2)**

Best Case Time Complexity [Big-omega]: **O(n*log n)**

Average Time Complexity [Big-theta]: **O(n*log n)**

Space Complexity: **O(n*log n)**


As we know now, that if sub-arrays **partitioning** produced after partitioning are unbalanced, quick sort will take more time to finish. If someone knows that you pick the last index as pivot all the time, they can intentionally provide you with array which will result in worst-case running time for quick sort.

To avoid this, you can pick random **pivot** element too. It won't make any difference in the algorithm, as all you need to do is, pick a random element from the array, swap it with element at the last index, make it the **pivot** and carry on with quick sort.

Space required by quick sort is very less, only O(n*log n) additional space is required.
Quick sort is not a stable sorting technique, so it might change the occurrence of two similar elements in the list while sorting.

## Implementation
> 
        /// <summary>
        /// This function takes last element as pivot, places the pivot element at its correct position in sorted array, 
        ///  and places all smaller(smaller than pivot) to left of pivot and all greater elements to right of pivot
        /// </summary>
       private static int Partition(int[] array, int low, int high)
        {
            int pivot = array[high]; // selecting last element as pivot

            int i = low - 1; // index of smaller element

            for (int j = low; j < high; j++)
            {
                // if current element is smaller than the pivot
                if (array[j] < pivot)
                {
                    i++; // increment index of smaller element

                    //swap array[i] & array[j]
                    CommonMethod.Swap(array, i, j);
                }
            }

            CommonMethod.Swap(array, i + 1, high);

            return i + 1;
        }

        /// <summary>
        /// The main function that implements QuickSort()
        /// </summary>
        /// <param name="array">Array to be sorted</param>
        /// <param name="low">Starting index</param>
        /// <param name="high">Ending index</param>
        private static void QuickSort(int[] array, int low, int high)
        {
            if (low < high)
            {
                //pi is partitioning index, arr[pi] is now at right place
                int pi = Partition(array, low, high);

                // Recursively sort elements before partition and after partition 
                QuickSort(array, low, pi - 1);
                QuickSort(array, pi + 1, high);
            }
        }

        //Swap method
        public static void Swap(int[] array, int i, int j)
        {
            if (i == j)
                return;

            int temp = array[i];
            array[i] = array[j];
            array[j] = temp;
        }

        public static void Sort(int[] array) => QuickSort(array, 0, array.Length - 1);
>