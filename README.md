# Grade Book

A grade book built with Python classes: students and courses with methods to add marks, averages turned into grades with a clear table, everything saved as JSON, and unit tests.

**Built for:** Workora Python Development, Task 3 (Student Grade Book with Classes)

## What it does

- Student and Course classes with methods to add marks and work out averages
- A grading table that turns an average into a grade, A+ to F
- Marks outside 0 to 100, text and duplicates are refused with a clear message
- Saves and loads the whole grade book as readable JSON
- A class report with course averages and the top student in each course
- Unit tests with unittest, including the edge cases and the errors

## Run it

1. Install Python 3.10 or newer.
2. Show the practice class: `python report.py data/class-bsc-cs-sem3.json`.
3. One report card: `python report.py data/class-bsc-cs-sem3.json --student R07`.
4. Record a mark: `python report.py data/class-bsc-cs-sem3.json --add R07 DB 64`.
5. Run the unit tests: `python -m unittest -v`.
6. Run the checks: `python check.py`.

## How I checked it

- `python check.py` runs the checks that came with the task.
- Ran the class report and the unit tests; their output is below.

## The classes

- **Student** holds a roll number, name and marks. It can add a mark, work out the average and grade, and convert to and from a dictionary.
- **Course** holds a code, title and enrolled students. It can enrol a student, add a mark, work out the course average and convert to a dictionary.
- **GradeBook** holds all students and courses. It can add them, and save and load everything as JSON.

## Grading table

| Grade | Lowest average |
|---|---|
| A+ | 90 |
| A | 80 |
| B | 70 |
| C | 60 |
| D | 50 |
| E | 40 |
| F | 0 |

## Tests

Run `python -m unittest -v`. The tests check:

- 90 is A+ and 89.99 is A
- the average of three marks
- an average over 100, a mark of 101 and a text mark are refused
- a student with no marks has no grade
- a course average skips a missing mark
- saving and loading gives the same grade book

```
test_90_is_a_plus (test_gradebook.GradeTests.test_90_is_a_plus) ... ok
test_average_of_three (test_gradebook.GradeTests.test_average_of_three) ... ok
test_average_over_100_refused (test_gradebook.GradeTests.test_average_over_100_refused) ... ok
test_below_a_boundary (test_gradebook.GradeTests.test_below_a_boundary) ... ok
test_course_average_skips_missing_mark (test_gradebook.GradeTests.test_course_average_skips_missing_mark) ... ok
test_mark_101_refused_and_not_kept (test_gradebook.GradeTests.test_mark_101_refused_and_not_kept) ... ok
test_no_marks_no_grade (test_gradebook.GradeTests.test_no_marks_no_grade) ... ok
test_save_and_load (test_gradebook.GradeTests.test_save_and_load) ... ok
test_text_mark_refused (test_gradebook.GradeTests.test_text_mark_refused) ... ok

----------------------------------------------------------------------
Ran 9 tests in 0.001s

OK
```

## Class report (text output)

```
B.Sc. Computer Science, semester 3 (made-up practice data): 12 students, 4 courses

Roll  Name               DS    DB    OS    DM  Average  Grade
R01   Aarav Mehta        88    92    79    95    88.50  A
R02   Diya Nair          98    95    91    97    95.25  A+
R03   Kabir Joshi        45    52    61    48    51.50  D
R04   Ananya Rao         72    68    85          75.00  B
R05   Vihaan Gupta       35    41    38    44    39.50  F
R06   Ishita Banerjee    81    77    88    90    84.00  A
R07   Rohan Das          66     -    59    71    65.33  C
R08   Sara Thomas        90    89    92          90.33  A+
R09   Arjun Pillai       58    63    55    49    56.25  D
R10   Meera Iyer       79.5    84    76    80    79.88  B
R11   Kunal Shah         40    42    45    39    41.50  E
R12   Zoya Khan           -     -     -     -        -  -
      Course average  68.41 70.30 69.91 68.11

  DS  Data Structures        top Diya Nair (98), 1 without a mark
  DB  Databases              top Diya Nair (95), 2 without a mark
  OS  Operating Systems      top Sara Thomas (92), 1 without a mark
  DM  Discrete Mathematics   top Diya Nair (97), 1 without a mark

Grades: A+ 2, A 2, B 2, C 1, D 2, E 1, F 1
```

## What this project taught me

I learned how to use classes and objects, save data as JSON and write unit tests. Testing was new to me. Next, I want to add a weighted average.
