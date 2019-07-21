[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
* * *

This module does not contain the generated JUnit test code, but instead provides all the implementations needed for the actual JUnit tests to get executed. Central concept and object is the *ExecutableExample* which contains all runtime information about the currently executed test case. The *ExecutionRuntimeInfo* is the class that collects all data for the current SysNat execution and stores as global context object all relevant data for the test execution and the finally created test report. Furthermore, this module contain the language template container that implement all the natural language instructions.

Its internals are:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/ModuleExecutionEnvironment.JPG)

* * *
[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
