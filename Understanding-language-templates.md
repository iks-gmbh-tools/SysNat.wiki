### What is a language template?

- A language template represents a wording pattern which can be used in nlxx-files to control the test application.
- A language template is implemented by a Java method and a LanguageTemplate annotation.
- To make a language template work, its annotation text must match exactly to a natural language instruction in a nlxx-file.
- The annotation text of a language template may contain any number of placeholders.
* * *
- Placeholders stands for data values or data items used in the natural language instructions of nlxx files.
- There are three kinds of placeholders: ^^, <> and ''
- The ^^ placeholder stands for a simple data value (e.g. name or number).
- The <> placeholder stands for a data object that is stored during the test case's runtime (kind of return value).
- The '' placeholder refers to a data object previously defined by an <> placeholder.
* * *
- A developer defines language templates in the language template container of an test application.

* * *
[Back](https://github.com/iks-github/SysNatTesting/wiki/How-to-set-it-up-%28Developer-Guide%29)