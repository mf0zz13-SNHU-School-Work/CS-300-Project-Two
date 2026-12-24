# ABCU Course Planner — Project Two Submission

**Status:** Historical duplicate. The C++ source and sample data in this repository are also preserved in [CS-300-Reflection](https://github.com/mf0zz13-SNHU-School-Work/CS-300-Reflection), which is the canonical portfolio entry because it includes the final project, data-structure analysis, and course reflection.

This console application reads an academic course catalog from a comma-separated file and stores each course in a custom, unbalanced binary search tree. A user can print the catalog in course-number order or search for one course and view its prerequisites.

## Implemented workflow

1. Prompt for a course-data filename.
2. Read each line into a course number, title, and zero or more prerequisite values.
3. Insert the course into a binary search tree keyed by course number.
4. Use in-order traversal to print an alphabetized course list.
5. Normalize a requested course number to uppercase and search the tree.

## Files

- [ABCU Advising Program.cpp](./ABCU%20Advising%20Program/ABCU%20Advising%20Program.cpp) — parser, course model, binary search tree, and menu
- [CS 300 ABCU_Advising_Program_Input.csv](./ABCU%20Advising%20Program/CS%20300%20ABCU_Advising_Program_Input.csv) — eight-course sample catalog
- [ABCU Advising Program.sln](./ABCU%20Advising%20Program/ABCU%20Advising%20Program.sln) — Visual Studio solution

## Build and run

The project targets the Visual Studio v143 toolset and Windows 10 SDK.

1. Install Visual Studio 2022 with the **Desktop development with C++** workload.
2. Open the solution and build the x64 Debug configuration.
3. Start the console program.
4. Choose menu option 1 and enter the path to the included CSV file before printing or searching.

The Visual Studio project has not been rebuilt for this README. The same source compiles under GCC 13, where loading the sample catalog, printing it, and looking up a course all gave the expected results.

## Data-structure behavior

Insertion and search cost O(h), where h is the tree height. In-order traversal costs O(n) and produces ordered course numbers. Because the tree is not self-balancing, sorted or otherwise unfavorable input can make its height O(n).

## Known limitations

- The parser is designed for the supplied simple comma-separated layout. It does not implement quoted-field handling or general CSV rules.
- Its structural check only counts delimiters; it does not cross-check prerequisite identifiers against the loaded catalog.
- A failed search returns without a dedicated “not found” message.
- The last course is skipped if the file does not end with a line break. The supplied file does.
- Typing a letter at the numeric menu makes the menu repeat endlessly.
- There is no automated test suite or portable build configuration outside the Visual Studio project.
- Generated Visual Studio files and build outputs are tracked.

## Academic context

This was completed as SNHU CS-300 Project Two. Course requirements and the sample input define the scenario; the repository presents Michael Foster's implementation of the planner. Use the [canonical repository](https://github.com/mf0zz13-SNHU-School-Work/CS-300-Reflection) when reviewing this project as portfolio work.
