* We have an archaism warning recommending nullptr over the integer constant 0 and macro NULL.  Now that these archaisms are gone, they should stay gone in spite of the slowdown of speedreading grep results.

* The use of function auto return type *simply* to document required equality of return types in non-template functions, is questionable.  IDE support for display of actual type on hover is not uniform (Visual Studio does have this).

* GCC 'class-memaccess' warnings have a very high false-positive rate warning against memset, that is disabled by a redundant void cast; e.g. memset((void*)&src, 0, sizeof(OS_Window));