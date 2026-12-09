# CampusAssist: Performance Study

## Method

`tools/benchmark.c` times the application's own functions with 1,000, 10,000 and 100,000 records.
Every figure is the **median of 5 runs**. Build with `make bench`, run `./bench`.

- Student IDs are sequential roll numbers (2102500000 + i). A separate worst-case test puts every ID in one hash bucket (multiples of 10,007).
- Search figures average 2,000 random existing IDs (200 for the slow scans).
- "Array scan" and "list scan" are the plain-search alternatives, shown for comparison.
- Student sorting is the application's `sortedStudents` (name order). Book sorting is `sortBooks` on a shuffled list.
- `gcc -O2`, 2-core Linux cloud container, CPU time from `clock()`. Two full runs agreed closely; the second is shown.

## Results

| Records | Student lookup, hash (µs) | Student lookup, worst case (µs) | Student lookup, array scan (µs) | Book search by ID, hash (µs) | Book search by ID, list scan (µs) |
| --- | --- | --- | --- | --- | --- |
| 1,000 | 0.0017 | 0.70 | 0.16 | 0.0016 | 0.74 |
| 10,000 | 0.0017 | 7.21 | 1.77 | 0.0025 | 7.80 |
| 100,000 | 0.0206 | 379.53 | 184.19 | 0.2210 | 518.14 |

| Records | Book title search, full scan (ms) | Sort students by name (ms) | Sort books by title (ms) |
| --- | --- | --- | --- |
| 1,000 | 0.030 | 0.12 | 0.13 |
| 10,000 | 0.303 | 1.81 | 2.27 |
| 100,000 | 3.286 | 26.81 | 81.10 |

| Complaints | Average insert (µs) |
| --- | --- |
| 1,000 | 0.86 |
| 5,000 | 8.81 |
| 20,000 | 50.94 |

## Observations

- **Hash lookup stays fast.** At 100,000 students a lookup takes 0.02 µs against 184 µs for an array scan, about 9,000 times faster. The hash time grows only slightly (0.0017 to 0.0206 µs) because chains lengthen to about 10 entries (n / 10,007) and caches miss more.
- **The hash has a worst case.** If every ID lands in one bucket, lookup is O(n): 380 µs at 100,000, slower than an array scan because chasing pointers is slower than reading an array. Sequential roll numbers spread evenly, so this does not happen with normal data. Resizing the table or using a better hash would protect against it.
- **Book search by ID needed a hash table too.** At 100,000 books, hash search takes 0.22 µs against 518 µs for walking the sorted list, about 2,300 times faster.
- **Title search is a scan, O(b × m).** It grows ten times for each ten times more books (0.03, 0.30, 3.3 ms), which is still instant for a campus library.
- **Both sorts are O(n log n) in theory.** Sorting the student pointer array took about 15 times longer for each ten times more records, close to the n log n prediction of 12 to 13 times. Sorting the linked list of books rose 17 times and then 36 times, and was about three times slower than the student sort at 100,000 records, because list nodes are scattered in memory and the list stops fitting in the cache.
- **Complaint insertion is O(c).** Twenty times more complaints made each insert about 59 times slower, worse than linear because of cache effects. A heap or one queue per priority would remove this, but at a few hundred complaints it costs microseconds.
- **Caveat.** Timings come from a shared cloud machine. Rerun `./bench` on your own computer for your submission and use that set of numbers.
