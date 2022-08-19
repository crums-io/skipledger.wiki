## Welcome to the skipledger wiki!

There's only a few pages here.. So not much structure to this wiki yet.

## Current Dev Activity

Embedding PDF templates in morsel files (`.mrsl`) that allow the *mrsl* tool to generate branded PDF reports from them.
These are configured via a JSON model of the PDF document to be generated. This JSON and any image resources referenced in
the object model (logos and such) are together embedded in the morsel file.

### Chinook Example 

* JSON template in morsel file: [queryTotal.json](./queryTotal.json)
* PDF from `.mrsl`: [report.pdf](./report.pdf)