### The Task:
This tutorial let you create the test application "Google-Search" together with an executable example which allows to automatically check whether a given web page is found by Google and listed in the search results. 


### Preconditions:
- A SysNat-workspace is set up.
- You know how to start SysNat.


### Doing:
a) Create new test application.

b) Create new executable example.

c) Apply executable example with imported test data.

d) Apply executable example with mass data.


Lessons to learn:
- *How to introduce a new SysNat test application.*
  This is not frequently done, but the prerequisite to run executable examples.
- *How to introduce a new executable example.*
  In early phases of developing the test infrastructure this is frequently done.
  After the test infrastructure is established and a large library of language templates exists, this is done rather infrequently.
- *How to handle test data.*
  In most cases it is not a good idea to "hard code" test data values within the natural language instructions of the executable examples (written into the nlxx files). Instead it is helpful to create bundles of test data values that describe a test object and write such bundles into separate test data files.
  To use test data values from test data files you have to write natural language instructions that contain placeholders instead of concrete values.
  If a dataset is assigned to the executable example, the concrete values are imported from a dataset defined in separate test data file.
- *How to handle mass data.*
  In some cases the same executable example has to be executed for a large number of datasets. Instead of doublicating this executable example for each data set, it is much more efficient to use parametrized tests and to store the test data in Excel files.
