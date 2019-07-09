[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)

* * *

_SysNat_ is a stand alone application that executes in two steps or phases. Firstly _SysNat_ generates program code for the test execution, secondly _SysNat_ calls a tool (_Maven_) to let the code executing:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowDoesItwork1.jpg)

When started, _SysNat_ reads each natural language input file and collects all the instructions used therein. Each instruction is mapped on Java methods that developers have made available for _SysNat_ in so-called LanguageTemplateContainer classes. The mapping is done via the method's annotations: 

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/TranslationOfInstructionsIntoCommands.jpg)

If all instructions can be mapped the instructions are translated into java code. For this purpose a JUnit Java class is generated that contains for each instruction the corresponding method call. To make this working the instruction code and the Java method call must be merged so that the data values from the instructions become part of the generated source code:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/TranslationOfDataValues.jpg)

The generated JUnit class is executed either by Maven or by the IDE used. _SysNat_ provides a non-technical test report which is also written in natural language (see [[Domain User Valuable Test Report]]) and launched automatically after execution.

* * *

[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)