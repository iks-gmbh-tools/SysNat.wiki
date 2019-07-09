[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
* * *

From time to time it occurrs that a new GUI field has to be introduced due to a new requirement. To adapt the test execution to this modification, some changes must be performed in the _SysNat_ resources. Those changes must match in specific way so that the test executions runs correctly. To understand the interplay between those changes keep in mind how _SysNat_ works:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowDoesItwork3.jpg)

Specifically this means that a domain user is supposed to add a new data value and a new low level instruction that uses this new data value. In addition, a developer is supposed to add a new mapping in the corresponding page object. If the type of GUI element is new, the developer may has to add a new language template in a language template container of the test application:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowToImplement1.jpg)

The interplay of these four _SysNat_ resource locations are explained in more details in the following figure:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowToImplement2.jpg)


* * *

[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
