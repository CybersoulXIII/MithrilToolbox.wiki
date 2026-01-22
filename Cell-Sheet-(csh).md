## Format-related information
Table storing format used for text storage and other, more complex data.
### Data types
These are the possible cell content formats that can be found in cell sheets:
* String (can be ASCII or Shift-JIS)
* Data (Offset + Length)
* Integer
* Float
* Null
* Empty
## Conversion-related information
* Usually, files are exported with the first line filled with 'null' values. That line should be left as is (it's actually the table header with its values stripped).