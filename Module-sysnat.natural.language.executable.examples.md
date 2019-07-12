[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
* * *

This module contains all stuff the domain user needs for applying *SysNat*. Technically it is a small module that only implements the high level calls of starting the *SettinsConfigDialogue*, starting the code generation or starting the test execution by calling Maven.

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/ModuleExecutableExampl.JPG)

If you are interested to only generate the JUnit code but do not want to execute it, you may start the class *SysNatJUnitTestCaseBuilder* as a *Java* application. The generation result will be found [here](https://github.com/iks-github/SysNat/tree/master/sources/sysnat.test.execution/src/test/gen).
* * *
[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
