[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
* * *

From time to time it occurrs that a new GUI field has to be introduced into a page of the test application due to a new requirement. To adapt the test execution to this modification in the test application, some changes must be performed in the _SysNat_ resources. Those changes must match in specific way so that the test executions runs correctly. To understand the interplay between those changes keep in mind how _SysNat_ works:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowDoesItwork3.jpg)

Specifically this means that a domain user is supposed to provide a new data value in a test data file and add a new (low level) natural language instruction that uses this new data value (see [Natural Language Scripts](https://github.com/iks-github/SysNat/wiki/Natural-Language-Scripts)). In addition, a developer is supposed to add a new mapping in the corresponding [page object](https://github.com/iks-github/SysNat/wiki/Understanding-Page-Objects). If the type of GUI element is new, the developer may has to add a new [language template](https://github.com/iks-github/SysNat/wiki/Understanding-natural-language-instructions) in a language template container of the test application:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowToImplement1.jpg)

The interplay of these _SysNat_ resource locations are explained in more details in the following figure:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/HowToImplement2.jpg)

Make sure that the resource locations surrounded by a red ellipse and connected by a red line match exactly. Knowing this resource locations combined with some experience with _SysNat_ execution, it is easy to quickly introduce a new GUI element.

* * *

[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
