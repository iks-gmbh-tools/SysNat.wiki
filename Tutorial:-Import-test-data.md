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

8. Finally, the placeholders must be mapped onto the values loded from the test data file. Add as first line in method **LanguageTemplatesGoogleSearchBasics.checkSearchResult**:

        possibleMatch = executableExample.getTestDataValue(possibleMatch);
**LanguageTemplatesGoogleSearchBasics.checkSearchResult**

And add as first line in method **LanguageTemplatesGoogleSearchBasics.enterSearchText**:

         searchString = executableExample.getTestDataValue(searchString);
9. Rebuild the code, start SysNat and check the test report.

10. In the nlxx file write a second scenario with the same instructions but a different test data file.

12. Create the test data file defined in the second scenario with any data of your choice.

12. Start SysNat and check the test report.


* * *
[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
