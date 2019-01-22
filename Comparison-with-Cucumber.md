[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
* * *

**Differences for the users applying SysNat**

|**Cucumber**|**SysNat**|
|------------|----------|
|Based on features which contain scenarios|Based on executable examples (correspond to scenarios) combined to behaviours (correspond to features)|
|Use of Gerkhin (BDD-Keyword-colletion) is a must|Use of BDD-Keywords is optional|
|Optimized for Declarative Formulation Style|Optimized for using Declarative and Imperative style or the combination of both|
|No support for natural language scripts|Reuse of a list of natural language instruction by natural language scripts|
|No support for import of test data from external sources|Supports import from text and excel files|
|No support to archive test results|An archive layer is integrated|
|Test reports simply repeats natural language instructions|Test reports contains detailed information about test execution|
|No support for Dynamic Test Objects|[Dynamic Test Objects](https://github.com/iks-github/SysNat/wiki/How-to-use-Dynamic-Test-Objects%3F) supported|
|Only Background supported as Feature Level Step|Supports four kinds of [Behaviour Level Instructions](https://github.com/iks-github/SysNat/wiki/How-to-use-Behaviour-Level-Instructions%3F)|
|Input are feature files which contain a feature with its scenarios|Input are natural language executable examples files which contain a behaviour with its [executable examples](https://github.com/iks-github/SysNat/wiki/What-is-an-executable-example%3F)|


**Differences from the developer's point of view**

|**Cucumber**|**SysNat**|
|------------|----------|
|Setup by installing plugins in your IDE|Setup by copying a prepared IDE that contains a Maven based workspace of sources required|
|No integrated communication layer (to be implemented in total by developers)|Communication layer for handling web applicatons via Selenium integrated (can be modified by developers if needed)|
|Developers implement step definition Java files to make natural language executable|Developers implement Java files called LanguageTemplateContainer to make natural language executable|
|Implementation of step definitions allow only one annotation per method|Implementation of language templates allow more than one annotations per method|
|Call of Step methods via reflection|Code generation of JUnit Java class|


* * *
[Back to Home](https://github.com/iks-github/SysNatTesting/wiki)
