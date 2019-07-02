[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)

* * *

## How to set up SysNat initially?

If you setup SysNat for you team, you have to make the initial decision whether your non-technical colleagues work with an IDE or with a "simple" text editor (e.g. Notepad++). In the last case SysNat is started by a batch file, in the first case by a launch configuration of the IDE (e.g. Eclipse or IntelliJ).

### Setup with IDE
1. Clone or download the content of this GitHub repository.
2. For Eclipse, read the _readme.txt_ file in the [eclipse subfolder](https://github.com/iks-github/SysNatTesting/tree/master/Eclipse). For IntelliJ, read the _readme.txt_ file in the [IntelliJ subfolder](https://github.com/iks-github/SysNatTesting/tree/master/IntelliJ).
3. Provide an installation of your IDE (see readme).
4. Start your IDE with the predefined batch files the repository's root directory: _SysNatIntelliJ.bat_ or _SysNatEclipse.bat_.
5. Import all projects of the [workspace subfolder](https://github.com/iks-github/SysNatTesting/tree/master/workspace) as maven projects into IDE (Eclipse or IntelliJ).
6. Execute Maven with goal install on project _sysnat.parent_.
7. Make sure that all class level, module level and system level tests run successful (See test executors in [quality assurance project](https://github.com/iks-github/SysNat/tree/master/workspace/sysnat.quality.assurance/src/test/java/com/iksgmbh/sysnat/test)).
8. Create a launch configuration for the main class [SysNatTestingExecutor](https://github.com/iks-github/SysNat/tree/master/workspace/sysnat.natural.language.executable.examples/src/main/java/com/iksgmbh/sysnat) and run it.
9. Use the ConfigSettingsDialog to select one of the predefined test applications, start the test execution and view the test result that is launched automatically after test execution.
10. Configure the view of your IDE for an easy use for non-technical team members. This is done by hiding development tools in the toolbar and of the pop down menus of the project editor. Useful non-development tools in the toolbar that are valuable for non-technicians are for instance "Save", "Save All", "Run", "Search", "Last edit location", "Back", "Forward". Non-useful tools are typical for development such as "Debug", "New Java Class", "New Java Package".


### Setup with Notepad++
A) Setup an IDE but ignore the final step 10.

B) Make sure that the IDE has compiled and build all projects (see step 6).

C) Close your IDE and start batch file _StartSysNatTesting.bat_ in the repository's root directory.

D) Make sure that SysNat starts correctly.

E) Start Notpad++ (v6.9 or higher), open menu View and select "Folder as workspace". 

F) Select [workspace/sysnat.natural.language.executable.examples](https://github.com/iks-github/SysNat/tree/master/workspace/sysnat.natural.language.executable.examples) as workspace dir.

G) Open menu Language and select "Define your language...".

H) Import file TODO.

Now a user without technical skills can start working on natural language instruction files with Notepad++. For executing SysNat the  batch file _StartSysNatTesting.bat_ is to be used.


* * *
[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
