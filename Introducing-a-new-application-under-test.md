[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
* * *
### How to set up a new test application?

**Note:** The first three steps can be done automatically by using the class *TestApplicationGenerator* (see this [tutorial](https://github.com/iks-github/SysNat/wiki/Tutorial%3A-Create-new-test-application)).

1. In your local workspace go to directory [sysnat.natural.language.executable.examples](https://github.com/iks-github/SysNatTesting/tree/master/workspace/sysnat.natural.language.executable.examples), open the text file _settings.config_ and add a new test application name to the list of allowed values already present (let us assume that the new application name is e.g. _MyTestApp_).

       # Values allowed / Mögliche Werte:
       # HomePageIKS, HelloWorldSpringBoot, MyTestApp
       Application_Under_Test = MyTestApp

2. Create a new properties file _MyTestApp.properties_ in [the execution properties directory](https://github.com/iks-github/SysNatTesting/tree/master/workspace/sysnat.test.runtime.environment/src/main/resources/execution_properties) (you may copy an existing properties file and adapt the property value).

3. Create a new source code package with a new Java file which represents a language template container. Name it _MyTestApp/LanguageTemplatesBasics_MyTestApp.java_ and locate it in [the language template package](https://github.com/iks-github/SysNatTesting/tree/master/workspace/sysnat.test.runtime.environment/src/main/java/com/iksgmbh/sysnat/language_templates). You may copy an existing language container Java file and delete all existing methods in it.

4. Create a new folder with a new empty executable example file which is going to contain the natural language instructions that control the test application. Name it _MyTestApp/FirstTest.nlxx_ and located in [the executable example directory](https://github.com/iks-github/SysNatTesting/tree/master/workspace/sysnat.natural.language.executable.examples/ExecutableExamples).

### Smoke test of the new test application setup

1. Put the following two lines into the newly created and still empty executable example file _FirstTest.nlxx_:

        XXID: <filename>
                
        Comment: This is a smoke test.

2. Start SysNatTesting, in the ConfigSettingsDialog select _MyTestApp_, select an environment that is defined in the _MyTestApp.properties_, start the test execution and view the test result. The test report is launched automatically containing the information of one successfully executed test and the test execution details (which is currently only one line of comment for the smoke test).

* * *
[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)