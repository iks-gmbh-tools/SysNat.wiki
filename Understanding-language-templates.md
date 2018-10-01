[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)
* * *
### What is a language template?

- A language template represents a wording pattern which can be used in nlxx-files to control the test application.
- A language template is implemented by a Java method and a LanguageTemplate annotation.
- To make a language template work, its annotation text must match exactly to a natural language instruction in a nlxx-file.
* * *
### What does an annotation text look like?
- An annotation text maybe represented by any sequence of characters.
- The annotation text may contain any number of placeholders.
- Placeholders stands for data values or data items used in the natural language instructions of nlxx files.
- There are three kinds of placeholders: ^^, <> and ''
- The ^^ placeholder stands for a simple data value (e.g. name or number).
- The <> placeholder defines a dynamic data object that is stored during the test case's runtime (kind of return value).
- The '' placeholder refers to a dynamic data object previously defined by an <> placeholder.
* * *
### Where is a language templates to implement?
- Language templates are implemented in the language template container of an test application.
- There may be more than one language template container of a single test application - the language template will be found in any of them (provided the language template container is located within the test application's package).

* * *
[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)