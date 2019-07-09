[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)

* * *

### The Task:
This tutorial let you create the test application "Google-Search" together with an executable example which allows to automatically check whether a given web page is found by Google and listed in the search results. 


### Preconditions:
- A [SysNat-workbench is set up](https://github.com/iks-github/SysNat/wiki/Setting-up-a-SysNat-workbench).
- You know how to start SysNat via the [[User Settings and the SettingsConfigDialogue]].


### Doing:
a) [[Tutorial: Create new test application]]

b) [[Tutorial: Create new executable example]]

c) [[Tutorial: Import test data]]

d) [[Tutorial: Use mass test data]]


Lessons to learn:
- *How to introduce a new SysNat test application.*
  This is not frequently done, but the prerequisite to run executable examples.
- *How to introduce a new executable example.*
  In early phases of developing the test infrastructure this is frequently done.
  After the test infrastructure is established and a large library of language templates exists, this is done rather infrequently.
- *How to handle test data.*
  In most cases it is not a good idea to "hard code" test data values within the natural language instructions of the executable examples (content of the nlxx files). Instead it is helpful to create bundles of test data values that describe a test object and write such bundles into separate test data files. Here you learn how to use test data files.
- *How to handle mass data.*
  In some cases the same executable example has to be executed for a large number of datasets. Instead of doublicating this executable example for each data set, it is much more efficient to use parametrized tests and to store the test data in Excel files.


* * *

[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
