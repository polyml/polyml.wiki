# Mutable data

The Poly/ML run-time system makes extensive use of the fact that in ML the content of most [cells](Cell.md) is fixed once they have been created and can no longer be changed.  These cells are known as *immutable*.  Examples include tuples and list cells.

ML does allow cells to be created whose contents can change and these are known as *mutable* cells.  Obvious examples are `ref` and `array` but mutexes and condition variables are also mutable.
