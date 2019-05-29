The key is to remember that each item you iterate through in the list, is itself, a list.

When you iterate with the first line of a for loop, you iterate to each sublist. You are not yet accessing the values within each sublist.

If you need to access the values within the sublist, you will then need an inner for loop that iterates through the iterator (example, for x in list1, for y in x).