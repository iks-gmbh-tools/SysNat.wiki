[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
To reference an import data file, use the stage instruction "TestData", e.g. 

    XXID: Create new Order
    TestData: OrderData

To use a non-hardcoded test data value (option b,c and d) you have to use a value reference.  If there is only one test dataset loaded the reference looks very simple:

    XXID: Example1
    TestData:
    |name|age|gender|
    |Lisa|20|female|

    Enter in field "Name" the value "::name".

If there are two or more datasets loaded the reference must contain the dataset's name. The name of the dataset is represented by the file name plus the order number of the dataset within the file.

    XXID: Example2
    TestData: OrderData

    Enter in field "Name" the value "OrderData_1::name".

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-run-executable-examples%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-write-and-use-natural-language-scripts%3F)

