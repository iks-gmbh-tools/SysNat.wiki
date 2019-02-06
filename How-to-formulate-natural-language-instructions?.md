[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
There are two very different kinds of styles how tests can be formulated in natural language. Although those two kinds clearly differ, they can be mixed and combined, so that a discrimination may become difficult. Those two kinds are called the **Imperative Style** and the **Declarative Style**. Both styles have advantages and disadvantages as shown in the following table.

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/DeclarativeVsImperative.jpg)


Some BDD-Testing tools such as _JBehave_ and _Cucumber_ favour the declarative style. To promote this style Gherkin has been put into existence, a tiny DSL that allows to structure test cases and make this structure very readable. Have a look on an example:

***
**Feature**: Managing orders

The order management view allows to create new orders and to modify or cancel them.

Requirement 1.2.3

User story: As a customer, I wish to create an order in order to start a business process.
    
**Scenario:** Create new order

**Given** the order overview is visible.

**When** a new  order is created

**Then** the overview table contains one more entry.

***

With _SysNat_ you can formulate the same without using the BDD-Keywords. However, a few stage instructions (such as Behaviour and XXID) are still necessary:

***
**Behaviour:** Order Management
    
The order management view allows to create new orders and to modify or cancel them.

Requirement 1.2.3

User story: As a customer, I wish to create an order in order to start a business process.
    
**XX-ID:** Create new order
    
The order overview is visible.

A new  order is created.

The overview table contains one more entry.


These two examples for the declarative style illustrate that there are no details provided about what is actually executed. With the imperative style this is very different:

**XXID:** Modify existing order
    
**Test-Phase:** Arrange

Click main menu "Order Management"

The value of "Due Date" in the most recently created or modified order is stored as <OldDueDate>.

Press "New" button.

**Test-Phase:** Act

Select in field "Due Date" a value of "7" days in the future.

Press "Save" button.

**Test-Phase:** Assert

The value of "Due Date" in the most recently created or modified order is stored as <NewDueDate>.

Do the date values of 'NewDueDate' and 'NewDueDate' differ by "7" days?
***

With _SysNat_ you may combine declarative and imperative style without mixing them. You can have the benefits from both styles by working with natural language scripts (see [How to write and use natural language scripts?](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-and-use-natural-language-scripts%3F)). Before you use the imperative style, please carefully consider the best practice [[Scalability in natural language testing]].

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-a-nlxx-file%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-run-executable-examples%3F)

