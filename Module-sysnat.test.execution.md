[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
* * *

This empty module exists to have a *Maven* project in which the *SysNatTestCaseGenerator* (see module [sysnat.testcase.generation](https://github.com/iks-github/SysNat/wiki/Module-sysnat.testcase.generation)) can write its generation result. Having written the *JUnit* classes, *SysNat* calls *Maven* (see module [sysnat.natural.language.executable.examples](https://github.com/iks-github/SysNat/wiki/Module-sysnat.natural.language.executable.examples)), the Maven project _sysnat.test.execution_ is used to compile the code and to let it execute by *Maven*.

* * *
[Back to Architectural Guide](https://github.com/iks-github/SysNatTesting/wiki/How-it-is-designed-%28Architectural-guide%29)
