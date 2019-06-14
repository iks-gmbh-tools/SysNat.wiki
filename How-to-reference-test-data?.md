[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *

To reference one or more import data file, use the stage instruction "TestData". If there is only one test dataset loaded the reference looks very simple:

    XXID: Example1
    TestData:
    |name|age|gender|
    |Lisa|20|female|

    Enter in field "Name" the value "::name".
 
If a external test data file is used that contains only one dataset, its dataset has the same name as the file. To reference a value in it, use a double colon followed by the value's name, e.g. 

    XXID: Create new Order
    TestData: OrderData1, OrderData2

    Enter in field "Name" the value "OrderData1::name".
    Enter in field "Name" the value "::name".

The latest referenced test data file has the highest priority, this means, if a value is found in OrderData1 and OrderData2, the value of OrderData2 is taken. To get the value from a lower priority data file, its file or its dataset name must be set before the double colon.

If there are two or more datasets loaded from a single data file, the reference must contain the dataset's name. The name of the dataset is represented by the file name plus the order number of the dataset within the file.

    XXID: Example2
    TestData: OrderData

    Enter in field "Name" the value "OrderData_1::name".

* * *
[Previous](https://github.com/iks-github/SysNat/wiki/How-to-define-test-data%3F) | [Next](https://github.com/iks-github/SysNat/wiki/How-to-write-and-use-natural-language-scripts%3F)

