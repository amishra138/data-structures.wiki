## Overview
Merge Sort follows the rule of **Divide and Conquer** to sort a given set of numbers/elements, recursively, hence consuming less time.
In the last two tutorials, we learned about Selection Sort and Insertion Sort, both of which have a worst-case running time of _O(n2)_. As the size of input grows, insertion and selection sort can take a long time to run.

Merge sort , on the other hand, runs in _O(n*log n)_ time in all the cases.

**Divide and Conquer**
If we can break a single big problem into smaller sub-problems, solve the smaller sub-problems and combine their solutions to find the solution for the original big problem, it becomes easier to solve the whole problem.
In Merge Sort, the given unsorted array with n elements, is divided into n sub-arrays, each having one element, because a single element is always sorted in itself. Then, it repeatedly merges these sub-arrays, to produce new sorted sub-arrays, and in the end, one complete sorted array is produced.

The concept of Divide and Conquer involves three steps:

1. **Divide** the problem into multiple small problems.
2. **Conquer** the sub-problems by solving them. The idea is to break down the problem into atomic sub-problems, where they are actually solved.
3. **Combine** the solutions of the sub-problems to find the solution of the actual problem.

## How Merge Sort Works?
* We take a variable p and store the starting index of our array in this. And we take another variable r and store the last index of array in it.
* Then we find the middle of the array using the formula (p + r)/2 and mark the middle index as q, and break the array into two sub-arrays, from p to q and from q + 1 to r index.
* Then we divide these 2 sub-arrays again, just like we divided our main array and this continues.
* Once we have divided the main array into sub-arrays with single elements, then we start merging the sub-arrays.

The following diagram from Wikipedia shows the complete merge sort process for an example array **{38, 27, 43, 3, 9, 82, 10}.**

![Merge Sort](https://www.geeksforgeeks.org/wp-content/uploads/Merge-Sort-Tutorial.png)

## Complexity Analysis of Merge Sort
Merge Sort is a recursive algorithm, quite fast and has a time complexity **O(n*log n)**.  It is also a stable sort, which means the "equal" elements are ordered in the same order in the sorted list.

As we have already learned in **Binary Search** that whenever we divide a number into half in every step, it can be represented using a logarithmic function, which is **log n** and the number of steps can be represented by log **n + 1** (at most)

Also, we perform a single step operation to find out the middle of any sub-array, i.e. **O(1)** .

And to merge the sub-arrays, made by dividing the original array of n elements, a running time of O(n) will be required.

Hence the total time for merge sort function will become **n(log n + 1)** , which gives us a time complexity of **O(n*log n)** .

Worst Case Time Complexity [ Big-O ]: **O(n*log n)**

Best Case Time Complexity [Big-omega]: **O(n*log n)**

Average Time Complexity [Big-theta]: **O(n*log n)**

Space Complexity: **O(n)**

* Time complexity of Merge Sort is O(n*Log n) in all the 3 cases (worst, average and best) as merge sort always **divides** the array in two halves and takes linear time to **merge** two halves.
* It requires **equal amount of additional space** as the unsorted array. Hence its not at all recommended for searching large 
  unsorted arrays.
* It is the best Sorting technique used for sorting **Linked Lists** .

## Implementation

> 

        /// <summary>
        /// Function to merge the sub arrays
        /// </summary>
        /// <param name="array">Array to sort</param>
        /// <param name="p">Starting index of the array</param>
        /// <param name="q">Mid index of the array</param>
        /// <param name="r">Last index of the array</param>
        private static void Merge(int[] array, int p, int q, int r)
        {
            int[] b = new int[array.Length]; //same size
            int i, j, k;
            k = 0;
            i = p;
            j = q + 1;

            while (i <= q && j <= r)
            {
                if (array[i] < array[j])
                {
                    b[k++] = array[i++];
                }
                else
                {
                    b[k++] = array[j++];
                }
            }
            while (i <= q)
            {
                b[k++] = array[i++];
            }

            while (j <= r)
            {
                b[k++] = array[j++];
            }

            for (i = r; i >= p; i--)
            {
                array[i] = b[--k];  // copying back the sorted list to a[]
            }
        }

        /// <summary>
        /// Merge sort funcion
        /// </summary>
        /// <param name="array">Array to sort</param>
        /// <param name="p">Starting index of the array</param>
        /// <param name="r">Last index of the array</param>
        private static void MergeSort(int[] array, int p, int r)
        {
            int q;
            if (p < r)
            {
                q = (p + r) / 2;
                MergeSort(array, p, q);
                MergeSort(array, q + 1, r);
                Merge(array, p, q, r);
            }
        }

       public static void Sort(int[] array) => MergeSort(array, 0, array.Length - 1);
>