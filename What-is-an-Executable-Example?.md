[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
An _Executable Example_ (in short XX) can be regarded as a test case or a scenario for the system under test. It describes one specific detail of the system's behaviour and contains expectations of the behaviour's outcome. Thus, each XX is supposed to represent a test case and _SysNat_ together with a developer of your team make this example executable. An XX consists of an unique ID (called XXID) and a list of natural language instructions. If your system under test (the test application) has a graphical user interface (GUI), you can watch during test execution how your natural language instructions controls the test application's GUI. 

Each test case (i.e. each XX) consists of two or more test phases. Most typically, there are three of them: 

1. Arrange preconditions (setting up the test context)
2. Perform the action(s) under test
3. Compare the action's outcome with your expectation

For this ubiquitous pattern in testing there exist different pattern names. One is called Arrange-Act-Assert, another is called Given-When-Then.

* * *
[Next](https://github.com/iks-github/SysNatTesting/wiki/What-is-a-nlxx-file%3F)
