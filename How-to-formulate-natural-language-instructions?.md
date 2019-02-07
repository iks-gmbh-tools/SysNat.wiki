[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
There are two very different kinds of styles how tests can be formulated in natural language. Although those two kinds clearly differ, they can be mixed and combined, so that a discrimination may become difficult. Those two kinds are called the **Imperative Style** and the **Declarative Style**. Both styles have advantages and disadvantages as shown in the following table.

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/DeclarativeVsImperative.jpg)


Some BDD-Testing tools such as _JBehave_ and _Cucumber_ favour the declarative style. To promote this style Gherkin has been put into existence, a tiny DSL that allows to structure test cases and make this structure very readable. Have a look on an example and note that the keywords are highlighted in bold:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/FeatureManagingOrders.jpg)

In _SysNat_ you can formulate declarative tests with and without these BDD keywords. If you do not like them you can use the formulation in the example above with _Given_, _When_, _Then_ and _And_ or you just omit them. However, _Feature_ and _Scenario_ are still needed as so-called _Stage Instructions_. Alternatively, you can use with _SysNat the imperative style and formulate in this way:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/BehaviourOrderManagement.jpg)

It is not a good idea to mix these styles within one file. Decide consciously to formulate clearly in one of these two styles. However, you can use advantages of both styles (see table above) by using [[Natural Language Scripts]].

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-a-nlxx-file%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-run-executable-examples%3F)

