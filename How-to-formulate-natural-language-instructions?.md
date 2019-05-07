[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
There are two very different kinds of styles how tests can be formulated in natural language. Although those two kinds clearly differ, they can be mixed and combined, so that a discrimination may become difficult. Those two kinds are called the **Imperative Style** and the **Declarative Style**. Both styles have advantages and disadvantages as shown in the following table.

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/DeclarativeVsImperative.jpg)


Some BDD-Testing tools such as _JBehave_ and _Cucumber_ favour the declarative style. To promote this style Gherkin has been put into existence, a tiny DSL that allows to structure test cases and make this structure very readable. Have a look on an example and note that the keywords are highlighted in bold:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/FeatureManagingOrders.jpg)

In _SysNat_ you can formulate declarative tests with and without these BDD keywords. If you do not like them you can just remove the _Given_, _When_, _Then_ and _And_ from the example above. However, _Feature_ and _Scenario_ are still needed as so-called _Stage Instructions_. Alternatively in _SysNat_, you can use the imperative style and formulate in this way:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/BehaviourOrderManagement.jpg)

In the last example, the Gherkin _Feature_ is called _Behaviour_ and the Gherkin _Scenario_ is called _XXID_ (short for eXecutable eXample IDentifier). The test case structure is provided here not by Gherkin _Given-When-Then_ but by the _Test-Phase_ stage instructions _Arrange-Act-Assert_.
 
It is not a good idea to mix these styles within one file. Decide consciously to formulate strictly your XXs either imperatively or declaratively. However, you can use the advantages of both styles (see table above) by using [[Natural Language Scripts]].

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-a-nlxx-file%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-run-executable-examples%3F)

