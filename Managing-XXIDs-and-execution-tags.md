The XX header contains two very important data values: XXID and Execution Tags. A possible problem exist with this to well use and that is a violation of the DRY principle. This principle tells us: Don't repeat yourself, i.e. do not maintain the same information twice. Stand-alone XX (single XX in one nlxx files) tend to have the same value as the nlxx file itself. This is why this information can be easily reused for defining XXIDs and execution tags. This is done by using the placeholder _/<filename/>_ as shown in the following example:

    XXID: <filename>
    Tags: <filename>
