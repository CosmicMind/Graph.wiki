### Overview

A **red-black tree** is a Binary Search Tree that uses a color property, which can either be **red** or **black**, to ensure the internal storage is **approximately balanced** in order to guarantee that basic dynamic-set operations take O(logn) time in the worst case.

GraphKit augments the red-black tree, to include an **order statistic**, which allows for **contiguous** index access like an Array data structure. Contiguous indices allow for a known key set when node keys may be completely sparse.
