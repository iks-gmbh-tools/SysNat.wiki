[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
* * *

1. Open file "*./sysnat.natural.language.executable.examples/ExecutableExamples/GoogleSearch/**WebPageCheck.nlxx***".

2. Replace line '*Enter search text "SysNat".*' by the new line '*Enter search text "::SearchText".*'

3. Replace line '*Search results contain "https://github.com/iks-github/SysNat".*' by the new line '*Search results contain "::ExpectedSearchResultText1".*'

4. Replace line '*Search results contain "Operate your software system".*' by the new line '*Search results contain "::ExpectedSearchResultText2".*'

5. Add line '*TestData: GoogleSearchSysNat*' below the XX line.

6. Create new text file "*./sysnat.natural.language.executable.examples/testdata/GoogleSearch/**GoogleSearchSysNat.dat***".

7. Give the new test data file the following content:

        SearchText=SysNat
        ExpectedSearchResultText1=https://github.com/iks-github/SysNat
        ExpectedSearchResultText2=Operate your software system

8. Start SysNat and check the test report.

9. In the nlxx file write a second scenario with the same instructions but a different test data file.

10. Create the test data file defined in the second scenario with any data of your choice.

11. Start SysNat and check the test report.


* * *
[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
