# Aim:To study and implement Sesarching Algorithm
# Software Required:
visual studio
# Theory:
Searching algorithms are essential tools in computer science used to locate specific items within a collection of data. When we search an item in an array, there are two most common algorithms used based on the type of input array.

+ Linear Search : It is used for an unsorted array. It mainly does one by one comparison of the item to be search with array elements. It takes linear or O(n) Time.
  
+ Binary Search : It is used for a sorted array. It mainly compares the array's middle element first and if the middle element is same as input, then it returns. Otherwise it searches in either left half or right half based on comparison result (Whether the mid element is smaller or greater). This algorithm is faster than linear search and takes O(Log n) time.

<ins>Linear Search – O(n) Time and O(1) Space</ins>:
It is the simplest searching algorithm that checks each element sequentially until the key is found or the collection is fully traversed. Works on both sorted and unsorted data

<ins>Binary Search – O(log n) Time and O(1) Space</ins>:
It works on sorted arrays by repeatedly dividing the search interval in half. If the target matches the middle element, return it; otherwise, continue searching left or right.

# Implementation:
The codes that demonstrate the two types of searching algorithms are,
+ Linear search
+ Binary Search

# Conclusion:
Through the above two codes the two searching techniques were explored in C++.
