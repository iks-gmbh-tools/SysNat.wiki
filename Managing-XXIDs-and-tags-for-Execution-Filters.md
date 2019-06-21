The XX header contains two very important data values: XXID and tags that are used as Execution Filter. A possible problem exist with these two values and that is a violation of the DRY principle. This principle tells us: Don't repeat yourself, i.e. do not maintain the same information twice. Stand-alone XX (single XX in one nlxx files) tend to have the same value as the name of the nlxx file. This is why the file name can be easily reused for defining XXIDs and execution tags. This is done by using the placeholder _filename_ as shown in the following example:

    XXID: <filename>
    Filter: <filename>

The same is true for nlxx files that describe a system behaviour and contains more than one XX. In this case, the placeholder _filename_ may be applied as shown in the following example:

    Behaviour: <filename>
    ...
    
    XXID: Example1
    Filter: <filename>
    ...
* * *
[Back to User Guide Main Page](https://github.com/iks-github/SysNatTesting/wiki/How-to-apply-it-(User-Guide))