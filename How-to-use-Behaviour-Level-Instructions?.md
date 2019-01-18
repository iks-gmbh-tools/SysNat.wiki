[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *

Behaviour Level Instructions are instructions that do belong either to no single XX or to all XX of a Behaviour. Instead they are adressed to the Behaviour itself. There are four different types:

|**Name**|Meaning|JUnit analog|
|--------|-------|------------|
|OneTimePrecondition|executed once before the first XX is started|@BeforeClass|
|Precondition|executed before each XX|@Before|
|Cleanup|executed after each XX|@After|
|OneTimeCleanup|executed once after the last XX has been executed|@AfterClass|

The use of these kind of instructions as shown here:

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/BehaviourLevelInstructions.JPG)

* * *
[Previous](https://github.com/iks-github/SysNat/wiki/How-to-use-Dynamic-Test-Objects%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-archive-test-results%3F)