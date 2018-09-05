
### General setup
1. Clone or download the sources.
2. Import the projects is maven projects into IDE (Eclipse or IntelliJ).
3. Make sure that all class level, module level and system level tests run successful.
4. Create a launch configuration for the main class _SysNatTestingExecutor_ and run it.
5. Use the ConfigSettingsDialog to select one of the predefined test applications, start the test execution and view the test result that is launched automatically after test execution.

### Test-Application-Specific Setup
1. Open file _SysNatExecutableExample/settings.config_ and add a new test application name to the list of names already present (let us assume that the application name is e.g. _MyTestApp_).
2. Create a new properties file _sysnat.test.execution/src/main/resource/execution_properties/MyTestApp.properties_ (you may copy an existing properties file and adapt the property value).
3. Create a new language template container _sysnat.test.execution/src/main/java/com/iksgmbh/sysnat/language_container/MyTestApp/MyTestAppBasics.java (you may copy an existing language container Java file and delete all methods in it).
4. Create a new executable example file __SysNatExecutableExample/ExecutableExample/MyTestApp/FirstTest.nlxx_ with the following two lines of code:
XXID: <filename>
Comment: This is a first Test.
5. Start SysNatTesting, select MyTestApp in the ConfigSettingsDialog, start the test execution and view the test result.
6. Add a single new line to the _FirstTest.nlxx_ file and restart the test execution.
7. Read the error message and use the suggestion there to add a new method to _MyTestAppBasics.java_.
8. Restart SysNatTesting again (if new natural language instruction and java method match, then the test result will contain no error).
9. Implement the body of the new java method (Use the guicontroller functions to manipulate the gui and do not forget to create a report message for each gui action). For instance:

    @LanguageTemplate("Click main item ^^.");
    public void clickMainMenuItem(String item); {
        executableExample.clickMainMenuItem(item);
        executableExample.addReportMessage("Main menu item <b>" + xy + "</b> was clicked.");
    }

10. Contact a domain expert and start a collaboration so that she or he defines what to test from a business point of view and you control the test application from the technical point of view (i.e. assure that the java code really performs the designated actions).

[Back](https://github.com/iks-github/SysNatTesting/wiki)