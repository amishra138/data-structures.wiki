## Selection Sort
It is conceptually the most simplest sorting algorithm. This algorithm will first find the smallest element in the array and swap it with the element in the first position, then it will find the second smallest element and swap it with the element in the second position, and it will keep on doing this until the entire array is sorted.

It is called selection sort because it repeatedly selects the next-smallest element and swaps it into the right place.
## How Selection Sort Works?
Following are the steps involved in selection sort(for sorting a given array in ascending order):
1. Starting from the first element, we search the smallest element in the array, and replace it with the element in the first position.
2. We then move on to the second position, and look for the smallest element present in the sub-array, starting from index 1, till the last index
3. We replace the element at the second position in the original array, or we can say at the first position in the sub-array, with the second smallest element.
4. This is repeated, until the array is completely sorted.

**Note:** Selection sort is an unstable sort i.e it might change the occurrence of two similar elements in the list while sorting. But it can also work as a stable sort when it is implemented using linked list.

## Complexity Analysis of Selection Sort
Worst Case Time Complexity [ Big-O ]: O(n2)

Best Case Time Complexity [Big-omega]: O(n2)

Average Time Complexity [Big-theta]: O(n2)

Space Complexity: O(1) - The good thing about selection sort is it never makes more than O(n) swaps and can be useful when memory write is a costly operation.

In Place : Yes, it does not require extra space.

## Implementation
```
 public class SelectionSorting
    {
        public static void Sort(int[] array)
        {
             // iterate and move boundary of unsorted subarray
            for (int i = 0; i < array.Length; i++)
            {
                // Find the index of minimum element in unsorted array
                int minIndex = i;

                for (int j = i + 1; j < array.Length; j++)
                {
                    if (array[j] < array[minIndex])
                    {
                        minIndex = j;
                    }
                }
                //Swap the found minimum element with the first  element
                CommonMethod.Swap(array, i, minIndex);
            }
        }
    }

public static void Swap(int[] array, int i, int j)
{
    if (i == j)
       return;

     int temp = array[i];
     array[i] = array[j];
     array[j] = temp;
}

```