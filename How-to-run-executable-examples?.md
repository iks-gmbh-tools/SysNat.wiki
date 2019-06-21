[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))
* * *
_SysNat_ may be started directly using the configuration settings read from the _config.settings_ file (ask your developer where to find it). Alternatively, a user settings dialogue comes up that shows you the current settings from the _config.settings_ file. You may change the predefined settings in the dialogue and start test execution with the new settings.

_SysNat_ always searches for all existing executable examples (XX) available for the defined test application. Unless the test execution is triggered without defining a so-called **Execution Filter** (also called *Execution Tag*) all of those XX are executed. Depending on the test application and the number of tests this may last many hours. To select a subset of XX for execution, define one or more tags as execution filter either in the _config.settings_ file or in the [[User Settings and the SettingsConfigDialogue]]. Available tags are defined in the header of the XX definitions. In addition, you can use each existing XXID as an execution filter to execute only this single XX. See also [[Managing XXIDs and tags for Execution Filters]].

The developer colleague who setup _SysNat_ for your team will show you where to find the _config.settings_ file and which Button you have to press to start the user settings dialogue. Following settings you are able to change:

    Application_Under_Test
    ExecutionFilter
    Browser
    Speed_of_Test_Execution
    Report_Name
    Archive_Directory
    Start_With_SettingsConfigDialog

* * *
[Previous](https://github.com/iks-github/SysNatTesting/wiki/How-to-formulate-natural-language-instructions%3F) | [Next](https://github.com/iks-github/SysNatTesting/wiki/How-to-define-test-data%3F)

