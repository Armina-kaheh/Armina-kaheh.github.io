---
title: Armina Kaheh
---

# Hi, I'm Armina Kaheh 👋

Computer Engineering student at **Bahçeşehir University**.
This page collects the data structures and algorithms I implemented in **C++** in *CMP2003 – Data Structures & Algorithms* (2026–2027).

**Skills:** C++ · Data Structures · Algorithms · Big-O Analysis · Git & GitHub

📫 [GitHub](https://github.com/Armina-kaheh)

---

## 🧱 CMP2003 Labs

| Lab | Topic | What I built | Code |
|:---:|-------|--------------|:----:|
| 3 | Complexity Analysis | Maximum subarray sum solved in O(n³), O(n²), and O(n) (Kadane's algorithm) with step counting, `steady_clock` timing, and empirical Big-O estimation | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab03-complexity-analysis) |
| 4 | Array List | Templated `arrayListType` supporting O(1) unordered `removeAt`, `removeAll` for duplicate occurrences, and `min()` / `max()` queries without STL containers | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab04-array-list) |
| 5 | Linked List | Templated singly linked list with O(1) `insertFirst`/`insertLast`, indexed `insertAt`/`removeAt`, `removeAll`, deep copy (`copyList` & `operator=`), and in-place `reverse()` | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab05-linked-list) |
| 6 | Array-Based Linked List & Recursion | Pointer-free `arrayLinkedList` using an array of cells and a free list (`getNode`/`freeNode`), plus recursive `isPalindrome` and `reversePrintFrom` | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab06-array-linked-list-recursion) |
| 7 | Stacks & Queues | Array and linked stacks, circular array and linked queues, and a balanced-brackets validator (`isBalanced`) built on `linkedStackType` | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab07-stacks-queues) |
| 8 | Searching & Hashing | Sequential, binary, and interpolation search with comparison counts, plus linear-probing (`hashTable`) and separate-chaining (`chainHashTable`) hash tables | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab08-searching-hashing) |
| 9 | Sorting | In-place `selectionSort` and `insertionSort`, `merge` for recursive `mergeSort`, and Lomuto `partition` for `quickSort` with timing benchmarks | [view](https://github.com/Armina-kaheh/Armina-kaheh.github.io/tree/main/labs/lab09-sorting) |

---

## 📈 Big-O cheat sheet (what I learned)

| Structure / algorithm | Search | Insert | Delete |
|---|:---:|:---:|:---:|
| Array list | O(n) | O(n) | O(n) |
| Linked list | O(n) | O(1) at the front | O(n) |
| Stack / Queue | – | O(1) | O(1) |
| Binary search (sorted array) | O(log n) | – | – |
| Hash table | O(1) average | O(1) average | – |

| Sort | Best | Worst |
|---|:---:|:---:|
| Selection sort | O(n²) | O(n²) |
| Insertion sort | O(n) | O(n²) |
| Merge sort | O(n log n) | O(n log n) |
| Quick sort | O(n log n) | O(n²) |

---

## 💡 My favorite lab

My favorite lab was **Lab 7 (Stacks & Queues)** because implementing both array-based and linked versions of each structure side by side made the trade-offs between fixed-capacity circular wrap-around and dynamic nodes really concrete. Handling edge cases like resetting `queueRear` when emptying a linked queue and tracking wrap-around indices in the circular queue took careful debugging, and putting the linked stack to work in `isBalanced` showed how cleanly a LIFO structure solves nested bracket matching.
