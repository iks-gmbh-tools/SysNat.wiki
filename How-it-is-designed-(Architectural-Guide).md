[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
* * *
_SysNat_ is a stand alone application depending on *Java*, *JUnit* and *Maven* and executes in two phases with two steps in each phase:

1.1 _SysNat_ reads its configuration (optionally modificable using the SettingsConfigDialogue).

1.2 _SysNat_ generates _Java_ code (_JUnit_ classes) for the test execution.

2.1 _SysNat_ calls Maven to compile the _Java code_ and to execute it via _JUnit_.

2.2 The data collected during test execution is written into the test report which is finally launched.

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowDoesItwork2.jpg)

_SysNat_ is based on the concept **Executable Example** (XX). An XX is a description of functionality in the test application in natural language which becomes executable by _SysNat_. To make this work, the following four components must play together:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowDoesItwork3.jpg)

***

The input required by _SysNat_ and the output created by _SysNat_ is shown by the following context diagram:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/ContextDiagramm.JPG)

Internally _SysNat_ is divided into the following eight modules represented each by a maven module:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/ModulesOverview.JPG)

The _SysNat_ sources contain nine *Maven* modules because there is also a parent module that contains the eight modules shown above.

For a closer look into the architecture follow the following links:

[[Module sysnat.natural.language.executable.examples]]

[[Module sysnat.testcase.generation]]

[[Module sysnat.test.runtime.environment]]

[[Module sysnat.quality.assurance]]

[[Module sysnat.test.execution]]

***

Main goal during development was (and still is) a maintainable code base. This can be achieved by applying [Clean Code](http://clean-coding-cosmos.de/) principles, such as building [modular software](https://leanpub.com/applied-modularity) and using [automated tests](https://github.com/iks-github/SysNat/wiki/Module-sysnat.quality.assurance) .


* * *
[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)