[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)

***

What should and can a [[ATDD/BDD/DDD-Tool]] be able of? The experience of SysNat's author is based on three long term projects that revealed the same findings. There are six important aspects which a good tool (such as _SysNat_ hopefully is) supports:

1. Import of test data from data files (sometimes provided by a different department or team and sometimes changing frequently)
2. Formulation of test execution in natural language with a minimum of restrictions
3. Translation of natural language into programm code and its execution during test runs
4. Communication with the application under tests (thereby collecting information about it)
5. Generation of a [[Domain User Valuable Test Report]] (which is much more than repeating the formulation of the test execution)
6. Means to backup or archive the test results

Whereas most BDD tools (e.g. Cucumber) only cover aspect two and three, SysNat covers all of them. Those aspects can be regarded as software layers:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/SysNatLayers.jpg)

The illustration above shows that the communication with the application under test is not necessarily restricted to UI test, so that backend tests and service tests and even database tests are possible. However, those deeper level communication must be implemented in the communication layer. Currently, only for the high level UI communication a predefined implementation for web applications exists in SysNat. However, introducing a second implementation of the GuiController interface (next to existing SeleniumGuiControl) is not a big deal if you know how to contol you application under test. The same is true for backend communication e.g. REST calls of services or database connections.

***

[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
