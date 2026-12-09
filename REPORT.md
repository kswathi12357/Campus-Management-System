# CampusAssist: Project Report

Data Structures group project

## Group members (equal contribution)

| Roll number | Name | Contribution |
| --- | --- | --- |
| 2102508354 | K.Swathi | 25% |
| 2102508250 | Hampana | 25% |
| 2102508353 | Jayashree | 25% |
| 2102508360 | Meghana VS | 25% |

All four members contributed equally to design, coding, testing, the report and the performance study.

## Problem

Student records, library services and maintenance complaints are handled separately on a campus. CampusAssist combines them in one menu-driven C application used by students and an administrator, so a library request refers to a registered student, issuing or returning a book updates availability and reservations, and every complaint belongs to the student who submitted it.

## Assumptions

- Student, book and complaint IDs are positive integers and unique. Roll numbers up to 2,147,483,647 are accepted.
- There is one administrator with a fixed password. Students log in with their ID only.
- Text fields hold up to 63 characters and cannot contain `|`.
- A student can have one copy of a given book, and cannot hold a request, a reservation and a loan for it at the same time.
- Removing a student who has a borrowed book is blocked. Removing any other student also removes their pending requests, reservations and complaints.
- The data files are plain text and are expected to be edited only through the program. Damaged lines are skipped with a warning.

## Requirements coverage

| Requirement | How it is met |
| --- | --- |
| Register, update, remove, display students | Student menu (administrator) |
| Find student by ID, stays practical as records grow | Hash table, O(1) average lookup |
| Students in useful orders | Lists by name, department and CGPA (merge sort) |
| Add, update, remove books, display catalog | Library menu (administrator), catalog in title order |
| Search a book by ID or title, show total and available copies | ID by hash table, title by case-insensitive search |
| Issue only when a copy is available, never negative | Requests are approved by the administrator; the copy count is checked on issue |
| Return a book, keep who borrowed what | Loans list with book and student |
| Reservation when all copies are issued, keep order | One FIFO queue per book |
| Offer a returned copy to the next eligible student | The copy is held and offered; the student accepts it, or the administrator issues it |
| Administrator views the waiting list, handles invalid or cancelled requests | Waiting list view, cancel option, invalid entries discarded automatically |
| Complaints about facilities with priority | Category (classroom, electrical, water, laboratory, library, other) and four priority levels |
| Next complaint by priority, fair order among equals | Sorted by (priority, submission ID) |
| Update status, students check status | Pending, in progress, resolved; students see their own complaints |
| Summaries and sorted reports | Reports menu: 11 separate reports and an all-in-one option |
| Save records and reload | Six text files, saved after every action |

## Design and data structures

The code is split into `main.c`, `util.c`, `students.c`, `library.c`, `complaints.c`, `reports.c`, `storage.c` and `campus.h`.

| Data | Structure | Reason |
| --- | --- | --- |
| Students | Hash table, 10,007 buckets, chaining | Fast lookup by ID as records grow |
| Student reports | Merge sort on an array of pointers | O(n log n) in every case, stable, records are not copied |
| Books by ID | Hash table, 4,099 buckets, chaining | Book search stays fast with many books |
| Books by title | Linked list kept sorted | Catalog in title order without sorting each time |
| Loans, pending requests | FIFO linked lists with a tail pointer | Arrival order, O(1) append |
| Reservations | One FIFO queue per book | Fair order, the next student is at the head |
| Complaints | Priority queue as a linked list sorted by (priority, ID) | Highest priority first, earlier submission first among equals |

For every book: total copies = copies on loan + copies held for offers + available copies. This holds after every operation and is rebuilt when data is loaded.

## Pseudocode

```
REQUEST(book, student)
  reject if student unknown, or already has the book, a request or a reservation for it
  if book.available == 0: reject, suggest RESERVE
  append (book, student) to the request queue

PROCESS_NEXT_REQUEST
  take the first request
  discard it if the student or book no longer exists, or the student holds the book
  if book.available > 0: available--, add loan
  else: append student to the book's waiting queue

RESERVE(book, student)
  same checks as REQUEST
  if book.available > 0: reject, suggest REQUEST
  append student to the book's waiting queue

RETURN(book, student)
  if no matching loan: reject
  delete loan, available++
  OFFER_NEXT(book)

OFFER_NEXT(book)
  for each waiting student in arrival order while available > 0:
      if student no longer exists or already holds the book: remove entry
      else mark entry offered, available--     (the copy is held for them)

ACCEPT_OFFER(book, student)
  if the student's entry is not offered: reject
  remove entry, add loan                        (availability is already reduced)

CANCEL(book, student)
  remove a pending request, or the reservation
  if the reservation was offered: available++, OFFER_NEXT(book)

ADD_COMPLAINT(c)
  walk the list while the node is more urgent, or equally urgent and older
  insert c there

TAKE_NEXT_COMPLAINT
  first pending complaint in the list: mark it in progress
```

## Complexity

n = students, b = books, l = loans, q = pending requests, w = students waiting for one book, c = complaints.

| Operation | Time |
| --- | --- |
| Find or register student | O(1) average, O(n) worst case |
| List students sorted | O(n log n) plus a scan of 10,007 buckets |
| Remove student | O(l + q + b + w + c) |
| Find book by ID | O(1) average |
| Add or update book | O(b) to place it in title order |
| Search by title | O(b × m) for a title fragment of length m |
| Request or reserve | O(l + q + w) for the duplicate checks |
| Process a request | O(l + w) |
| Return a book | O(l + w) |
| Accept an offer or cancel | O(w) |
| Sort books by title | O(b log b) |
| Add complaint | O(c) |
| Take next complaint | O(c) worst case |
| Load or save all data | O(n + b + l + q + w + c) |

Storage is O(n + b + l + q + w + c) plus two fixed hash tables (10,007 and 4,099 pointers). Sorting students needs O(n) extra space for the pointer arrays.

## Testing and results

`make test` runs 66 automated checks, all passing, including under AddressSanitizer and UndefinedBehaviorSanitizer.

| Area | What is checked |
| --- | --- |
| Requests and issue | Request submitted, duplicate refused, administrator approval issues the copy, request refused when no copy is free |
| Reservations | Queue order, borrower cannot reserve, return offers the copy to the first student, others cannot take it, offer accepted, availability correct |
| Cancelling | Cancelling an offered copy frees it or passes it on; data survives a restart |
| Students | 10-digit roll numbers, sorting by name, department and CGPA, duplicate ID, invalid CGPA, students see only their own record |
| Removing students | Blocked while a book is borrowed; reservations and complaints removed otherwise |
| Books | Add, search by ID, case-insensitive title search, update, remove, removal blocked while copies are issued, return of an unborrowed book |
| Complaints | Priority order, fair order among equals, category, status update, student sees own complaints only, priority change |
| Reports | Summary and the other reports |
| Damaged files | Duplicate IDs, invalid lines, unknown references and impossible counts are repaired or skipped with a warning |
| Bad input | Letters, negative and overflowing numbers, overlong lines and end of input |

Further checks: 800 random sessions of 300 inputs each ran with no crash, hang or memory error, and in 500 random sessions the saved data stayed consistent (copies add up, no duplicate loans, nothing refers to a missing student or book).

## Performance study

Full details are in `PERFORMANCE.md`. Measured with `gcc -O2` on a 2-core Linux cloud container, median of 5 runs.

| Records | Student lookup, hash (µs) | Student lookup, array scan (µs) | Book search, hash (µs) | Book search, list scan (µs) | Sort students (ms) | Sort books (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 0.0017 | 0.16 | 0.0016 | 0.74 | 0.12 | 0.13 |
| 10,000 | 0.0017 | 1.77 | 0.0025 | 7.80 | 1.81 | 2.27 |
| 100,000 | 0.0206 | 184.19 | 0.2210 | 518.14 | 26.81 | 81.10 |

Hash lookup stays thousands of times faster than scanning at 100,000 records. Its worst case, with every ID in one bucket, is O(n) (380 µs at 100,000). Sorting the student array grows close to n log n; sorting the book list grows faster at 100,000 records because of cache misses. Complaint insertion is O(c): 0.86 µs at 1,000 complaints and 50.94 µs at 20,000.

## Limitations and future work

- Students log in with their ID only; passwords would improve security.
- Complaints and loans are linked lists; a heap and an index of loans by student would make those operations faster for very large data.
- The student hash table has a fixed size and could be resized as it fills.
- Data is stored in text files; a binary format or database would be faster to load.

## Individual contributions

Each member contributed 25%.

| Roll number | Name | Share |
| --- | --- | --- |
| 2102508354 | K.Swathi | 25% |
| 2102508250 | Hampana | 25% |
| 2102508353 | Jayashree | 25% |
| 2102508360 | Meghana VS | 25% |

Shared work: data structure design, coding of all modules, testing, report, performance study and demonstration preparation.
