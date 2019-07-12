[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)

* * *

## How to set up SysNat initially?

If you setup _SysNat_ for you team, you have to make the initial decision whether your non-technical colleagues will work with an IDE or with a "simple" text editor (e.g. _Notepad++_). In the last case _SysNat_ is started by as a *Java* application from a batch file, in the first case by a launch configuration of your IDE (e.g. _Eclipse_ or _IntelliJ_).

### Setup with IDE
For Eclipse, follow the instructions of [readme.md](https://github.com/iks-github/SysNatTesting/tree/master/Eclipse/readme.md). For IntelliJ, follow this [readme.md](https://github.com/iks-github/SysNatTesting/tree/master/IntelliJ/readme.md). If you wish to setup your own workspace with Eclipse or your own project in IntelliJ then make sure to define all settings and launch configurations mentioned in the readme files. Escecially take care to configure the view of your IDE for an easy use for non-technical team members. This is done by hiding development tools in the toolbar and of the pop down menus of the project editor. Useful non-development tools in the toolbar that are valuable for non-technicians are for instance "Save", "Save All", "Run", "Search", "Last edit location", "Back", "Forward". Non-useful tools are typical for development such as "Debug", "New Java Class", "New Java Package".

Having your IDE closed and the SysNat directory zipped, you have a portable SysNat workbench fully configurated that you may ship to your non-technical colleges who apply SysNat as non-technical user. The zip may around 2 GB large, but it really contains all need to execute SysNat and its Executable Examples. Since many paths are defined relatively, you only have to adapt few paths for a new location of the portable SysNat workbench. Ideally only the **root_path** in the [execution.properties](https://github.com/iks-github/SysNat/blob/master/sources/sysnat.test.runtime.environment/src/main/resources/execution_properties/execution.properties).

If you provide the SysNat workbench to your non-technical collegues (which will likely refuse to work with a developer IDE) make sure to minimize the technical look of the IDE. Hide toolbar buttons only used by developers and activate the **SysNat user view** which only presents files a domain user needs to apply SysNat. 

![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/SysNatUserView.jpg)

This lets your IDE look like a simple text editor and increases the motivation for non-developers to use it.
 
### Setup with Notepad++
A) Setup an IDE but ignore the *SysNat User View*.

B) Make sure that the IDE has compiled and build all projects.

C) Close your IDE and start Notepad++ by the batch file *SysNat_Notepad++.bat* in the repository's root directory. It starts a Portable Notepad++ with several _SysNat settings_ predefined.

D) Make sure that _Notepad++_ shows in a view on the left the _SysNat_ directory, its subfolders and files.

E) Make sure that *.nlxx and *.nls files have syntax highlighting. Otherwise you can import the customized language from file "./SysNat/Notepad++/SysNatSyntaxHighlightingNotepadPP.xml" and associate this SysNat language with nlxx- and nls-files.

F) Make sure that the following Run configurations are available:
- _Run SysNatTesting_
- _Delete test reports_
- _Delete PDF files in Download directory_

Now a user without technical skills can start working on natural language instruction files with Notepad++. For executing _SysNat_ the Run configuration "Run SysNatTesting" is available in the Run menu. This configurations starts the batch file "./SysNat/Notepad++/StartSysNatTesting.bat".


* * *
[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
