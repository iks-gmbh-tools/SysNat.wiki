[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
Parametrized tests are similar to executable examples (XX) that are executed with the stage instruction _TestData_. The differences is, that the XX with TestData is executed only ones whereas parametrized XX (XX with the stage instruction _Test-Parameter_) are executed multiple times. Imagine, the test data file _OrderData.xlsx_ contains five datasets. That would mean that the following XX definition would cause five tests being executed all using the same instructions but different data:

    XXID: Create order
    Test-Parameter: OrderData
    
    Execute script "Create order".

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-and-use-natural-language-scripts%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-archive-test-results%3F)

