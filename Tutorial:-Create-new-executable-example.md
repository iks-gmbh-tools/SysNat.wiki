[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
* * *

1. Create new text file *"./sysnat.natural.language.executable.examples/ExecutableExamples/**GoogleSearch/WebPageCheck.nlxx***".

2. Give this nlxx-file the following content:

       XX: Search for SysNat with Google

       Enter search text "SysNat".

3. Start SysNat and read the message in the error report. As non-developer you now need help.

4. As developer, have a look into the console output. The message there contains information how the problem can be solved by creating a new java method. A suggestion what the new method is supposed to like like is already available in the console. Copy the suggestion for the new method and paste it into the Language Template Method Block of java file **LanguageTemplatesGoogleSearch**. Rename the method to something meaningful.

       @LanguageTemplate(value = "Enter search text ^^.")
       public void replaceByAnExpressiveMethodName(String SysNat)
       {
           // Implement here code that corresponds to the Language Template's promise.
           // And don't forget to create a report message entry!
       }


5. Paste the suggestion into the file "*./sysnat.test.runtime.environment/src/main/java/com/iksgmbh/sysnat/language_templates/googlesearch/**LanguageTemplatesGoogleSearchBasics.java***".

6. Give the new method the name enterSearchText and the following body:

       getGuiController().insertText(searchString, "q");
       executableExample.addReportMessage("Search text <b>" + searchString + "</b>" entered.);

7. Add the following line to the nlxx-file:

       Start search.
       Search results contain "https://github.com/iks-github/SysNat".
       Search results contain "Operate your software system"

8. Repeat step 4 and 5.

9. Give the new method the name startSearch and the following body:

       getGuiController().pressEnter();
       executableExample.addReportMessage("Search started.");

10. Add the following lines to the nlxx-file:

       Search results contain "https://github.com/iks-github/SysNat".
       Search results contain "Operate your software system"

11. Repeat step 4 and 5.

12. Give the new method the name checkGoogleSearchResult and the following body:

        boolean ok = executableExample.isTextCurrentlyDisplayed(possibleMatch); 
        String question = "Is text <b>" + searchText + "</b> " + QUESTION_IDENTIFIER; 
        executableExample.answerQuestion(question, ok); 

13. Start SysNat. It should run without problems.

14. Check the test report. It should contain the executed steps.

* * *
[Back](https://github.com/iks-github/SysNat/wiki/Google-Search-Tutorial)
