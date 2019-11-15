Analysing and comparing the structure of a document is one of three different approaches of the [[SysNat DocVal Framework]]. To define structure information an Excel file is needed that contains a definition of document parts in the following form:


![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/DocValPartDefinition.jpg)


In addition to this part definitions, one ore more possible structures can be defined in the following form:


![](https://raw.github.com/iks-github/SysNatTesting/master/documentation/Figures/DocValStructureDefinition.jpg)


To enable SysNat to find these document structure data, a dat-file must exist with the following properties:

    ExcelFile=EBookStructureInfo.xlsx
    
    PartsExcelSheet=Parts
    PartsRootCell=B3
    
    StructuresExcelSheet=Structures
    StructuresRootCell=C2

A root cell is the upper left cell of a data matrix and a matrix is a square of cells in a Excel sheet that is surrounded by empty cells.

Having prepared these structure data, it can be used by one of the two following natural language instructions:

    Does structure of document 'MyDocument.pdf' in assumption of structure information from ^PdfStructureInfo.dat^ match structure ''?
    Does structure of document 'MyDocument.pdf' in assumption of structure information from ^PdfStructureInfo.dat^ match the content in text file "ExpectedDocumentStructure.txt"?
   
[Back to DocVal](https://github.com/iks-github/SysNat/wiki/SysNat-DocVal-Framework)