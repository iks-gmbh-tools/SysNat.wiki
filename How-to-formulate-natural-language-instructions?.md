[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
There are two very different kinds of styles how tests can be formulated in natural language. Although those two kinds clearly differ, they can be mixed and combined, so that a discrimination may become difficult. Those two kinds are called the **Imperative Style** and the **Declarative Style**. Both styles have advantages and disadvantages as shown in the following table.

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/DeclarativeVsImperative.jpg)


Some BDD-Testing tools such as _JBehave_ and _Cucumber_ favour the declarative style. To promote this style Gherkin has been put into existence, a tiny DSL that allows to structure test cases and make this structure very readable. Have a look on an example and note that the keywords highlighted in bold:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/FeatureManagingOrders.jpg)

With _SysNat_ you can formulate the same without using the BDD-Keywords. However, a few stage instructions (again highlighted in bold) are still necessary:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/examples/BehaviourOrderManagement.jpg)

It is not a good idea to mix these styles within one file. Decide consciously to formulate clearly in one of these two styles. However, you can use advantages of both styles (see table above) by using [[Natural Language Scripts]].

With _SysNat_ you may combine declarative and imperative style without mixing them. You can have the benefits from both styles by working with natural language scripts (see [How to write and use natural language scripts?](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-and-use-natural-language-scripts%3F)). Before you use the imperative style, please carefully consider the best practice [[Scalability in natural language testing]].

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-a-nlxx-file%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-run-executable-examples%3F)

