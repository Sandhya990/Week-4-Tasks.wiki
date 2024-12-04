## Task 4: Sorting, Searching, and Merging

### Goal: Practice sorting, searching, and merging in an HMI-related context.

**Scenario:**

A new feature requires merging two lists of controls into a single sorted list for efficient access.

_**Steps:**_

**Sorting:**

Sort the controls by their ID using std::sort.
Use std::stable_sort to maintain relative order for controls with equal IDs.

**Binary Search:**

Search for a control by ID using std::lower_bound and std::upper_bound.

**Merging:**

Merge two sorted lists of controls using std::merge.
Use std::inplace_merge to combine controls from two different segments in the same list.

**Set Operations:**

Use std::set_union and std::set_intersection to identify common and unique controls.