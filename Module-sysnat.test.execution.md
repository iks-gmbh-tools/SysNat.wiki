[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
* * *

This empty module exists to have a *Maven* project in which the *SysNatTestCaseGenerator* (see module [sysnat.testcase.generation](https://github.com/iks-github/SysNat/wiki/Module-sysnat.testcase.generation)) can write its generation result. Having written the *JUnit* test classes, *SysNat* calls *Maven* (see module [sysnat.natural.language.executable.examples](https://github.com/iks-github/SysNat/wiki/Module-sysnat.natural.language.executable.examples)) for the project _sysnat.test.execution_. That way, the generated test code gets compiled and executed.

* * *
[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
