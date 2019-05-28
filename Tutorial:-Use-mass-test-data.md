[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
* * *

1. Open file "*./sysnat.natural.language.executable.examples/ExecutableExamples/GoogleSearch/**WebPageCheck.nlxx***".

2. Dublicate an existing executable example and give the new executable example the name "*Parametrized Web Page Check*".

3. Replace line '*TestData: GoogleSearchSysNat*' by the new line '*Test-Parameter: GoogleSearchMassData*'.

4. Create new Excel file "*./sysnat.natural.language.executable.examples/testdata/GoogleSearch/**GoogleSearchMassData.xlsx***".

5. Open excel file and enter at an arbritrary position the following data:

        |root cell            |SearchText|ExpectedSearchResultText1           |ExpectedSearchResultText2|
        |GoogleSearchMassData1|SysNat    |https://github.com/iks-github/SysNat|Operate your software system|
        |GoogleSearchMassData2|IKS GmbH  |https://www.iks-gmbh.com            |IKS GmbH: Individuelle Softwareentwicklung und IT-Beratung|

6. Start SysNat and check test report.


* * *
[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
