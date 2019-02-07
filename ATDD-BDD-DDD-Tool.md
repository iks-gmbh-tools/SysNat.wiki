[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
* * *

The central concept of _SysNat_ is the Executable Example (XX). An XX has two basic properties that both change over time so that alltogether four purposes exist for working with XXs:

|Property|Early Stages|Later Stages|
|--------|------------|------------|
|Explain business logic|Requirement Specification|System Description|
|Executable|Assure requirement is completely implemented|Assure system behaviour is still the same|

In the field of sofware development three movements exist that suggest at least one of these purposes: **Acceptance Test Driven Development** (ATDD), **Behaviour Driven Development** (BDD) and **Domain Driven Development** (DDD). The combined advantages of the best practises these movements teach can be achieved by working with XXs:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/BDD_ATDD_DDD_XX.jpg)

A new functionality firstly exists as an idea which is at some time specified by a requirement. If a ubiquetous language (DSL) exist to describe system behaviour and business logic, it can be used to specify new requirements. At best this DSL allows to formulate examples in natural language because this is most intuitive and understandable. Ideally, the examples written for a new requirement contain the expected outcomes of the system behaviour described. In this case, a tool can be used that translates the steps to perform or to apply the business logic into programm code. By this, the example becomes executable. The XX can now be used repeatedly to assure that the requirement is going to be implemented in the specified way. Anytime later, when the implementation of the new requirement is in production and the next requirement is being implemented, the XX serves both as regression test and as software description simultaneously.

When the modification of an current system behaviour is necessary. This procedure starts again. The XX represents and remains the single point of truth.

* * *
[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
