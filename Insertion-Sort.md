## Overview
Consider you have 10 cards out of a deck of cards in your hand. And they are sorted, or arranged in the ascending order of their numbers.

If I give you another card, and ask you to insert the card in just the right position, so that the cards in your hand are still sorted. What will you do?

Well, you will have to go through each card from the starting or the back and find the right position for the new card, comparing it's value with each card. Once you find the right position, you will insert the card there.

Similarly, if more new cards are provided to you, you can easily repeat the same process and insert the new cards and keep the cards sorted too.

This is exactly how insertion sort works. It starts from the index 1(not 0), and each index starting from index 1 is like a new card, that you have to place at the right position in the sorted sub-array on the left.

### Some of the important characteristics of Insertion Sort:
* It is efficient for smaller data sets, but very inefficient for larger lists.
* Insertion Sort is adaptive, that means it reduces its total number of steps if a partially sorted array is provided as 
   input, making it efficient.
* It is better than Selection Sort and Bubble Sort algorithms.
* Its space complexity is less. Like bubble Sort, insertion sort also requires a single additional memory space.
* It is a **stable** sorting technique, as it does not change the relative order of elements which are equal.

**Uses: Insertion sort is used when number of elements is small. It can also be useful when input array is almost sorted, only few elements are misplaced in complete big array.**

## How Insertion Sort Works?
Below are the steps involved in insertion sort

* We start by making the second element of the given array, i.e. element at index 1, the key. The **key** element here is the new card that we need to add to our existing sorted set of cards(remember the example with cards above).
* We compare the key element with the element(s) before it, in this case, element at index 0:
  * If the key element is less than the first element, we insert the key element before the first element.
  * If the key element is greater than the first element, then we insert it after the first element.
* Then, we make the third element of the array as **key** and will compare it with elements to it's left and insert it at the right position.
* And we go on repeating this, until the array is sorted.

> After picking a key, we start iterating over the elements to the left of the key.

> We continue to move towards left if the elements are greater than the key element and stop when we find the element which is less than the key element.

> And, insert the key element after the element which is less than the key element.
## Complexity Analysis of Insertion Sort
Worst Case Time Complexity [ Big-O ]: O(n2)

Best Case Time Complexity [Big-omega]: O(n)

Average Time Complexity [Big-theta]: O(n2)

Space Complexity: O(1)

Algorithmic Paradigm: Incremental Approach

Sorting In Place: Yes

Stable: Yes

## Implementation
```
public class InsertionSorting
    {
        public static void Sort(int[] array)
        {
            int i, j, key;
            //iterate from 2nd element of the array
            for (i = 1; i < array.Length; i++)
            {
                j = i;
                while (j > 0 && array[j] < array[j - 1])
                {
                    key = array[j];
                    array[j] = array[j - 1];
                    array[j - 1] = key;
                    j--;
                }
            }

            CommonMethod.PrintOut(array);
        }
    }

```