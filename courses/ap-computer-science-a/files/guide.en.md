# ArrayList tracing

Remove every negative number from a Java `ArrayList<Integer>` containing `[-3, 5, -2, -1]`. Record each index, its value and the list after each removal.

**Trace backwards** Start at `list.size() - 1`. Index 3 removes −1, index 2 removes −2, index 1 keeps 5 and index 0 removes −3. The result is `[5]`. A removal shifts only elements already checked to the right of that index. With an empty list, the starting index is −1, so the test `i >= 0` skips the loop.
