[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
* * *
_SysNat_ is a stand alone application that executes in two steps or phases. Firstly, _SysNat_ generates program code for the test execution, secondly, _SysNat_ calls a tool (Maven) to let the code executing:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowDoesItwork2.jpg)


Main goal during development was and is to create a maintainable code base. This can be achieved by applying [Clean Code](http://clean-coding-cosmos.de/) principles, such as building [modular software](https://leanpub.com/applied-modularity).

SysNat itself is a Stand-Alone-application technically depending on Java, JUnit and Maven:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/ContextDiagramm.JPG)

Internally SysNat is divided into the following components:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/ModulesOverview.JPG)

For a closer look into the architecture follow the following links:

[[Module natural.language.executable.examples]]

[[Module testcase.generation]]

[[Module test.runtime.environment]]

* * *
[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)