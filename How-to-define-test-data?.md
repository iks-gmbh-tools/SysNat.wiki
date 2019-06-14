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
    |Lisa|20 |female|
    |Bob |19 |male|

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

Excel- files must be located in the directory "./testdata/<test application>" or one of its subdirectories, e.g. "./testdata/TestApp/OrderCreation/OrderData.xlsx". These files contain test data as a table like in option b). Read more details about [[Importing Excel Data]].

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-run-executable-examples%3F) | [Next](https://github.com/iks-github/SysNat/wiki/How-to-reference-test-data%3F)

