[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
There are four options to define test data. Two of those options are using an import mechanism, the two others define test data within the nlxx file.

#### a) Hardcoded test data
Hardcoded means that data values are embedded in the instruction line, e.g. 
 
    Enter in field "Name" the value "James Bond". 

To hardcode field names is a good thing to do, but to hardcode the actual test data does not allow to execute the current XX with different test data. 

#### b) In-file-embedded test data

With the stage instruction "Example Data" or "TestData" in the XX definition's header you may define any number of datasets within the nlxx file. This is done by providing a data table in the following format:

    TestData:
    |name|age|gender|
    |Lisa|20|female|
    |Bob|19|male|

#### c) Imported test data from dat-files.

Dat-files must be located in the directory "./testdata/<test application>" or one of its subdirectories, e.g. "./testdata/TestApp/OrderCreation/OrderData.dat". These files contain test data as keyvalue pairs, e.g.

    name=Lisa
    age=20
    gender=female
    -
    name=Bob
    age=19 
    gender=male

Datasets are separated by a "-" line.

#### d) Imported test data from Excel-files

Excel- files must be located in the directory "./testdata/<test application>" or one of its subdirectories, e.g. "./testdata/TestApp/OrderCreation/OrderData.xlsx". These files contain test data as a table in option b). To read  test data from an excel file...

TODO: add Excel documatation

* * *

To address import data (option c and d) use the stage instruction "TestData", e.g. 

    XXID: Create new Order
    TestData: OrderData

To address a non-hardcoded test data value (option b,c and d) you have to use a value reference.  If there is only one test dataset loaded the reference looks very simple:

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

