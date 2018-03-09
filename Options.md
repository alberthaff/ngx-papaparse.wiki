Options and callbacks are added as the second parameter in `papa.parse()` and `papa.unparse()`.


## Parse
| Option            | Type                          | Explanation   |
| ----------------- | ----------------------------- | ------------- |
| delimiter         | string \| (input) => any      | The delimiting character. Leave blank to auto-detect. It can be a string or a function. If string, it must be one of length 1. If a function, it must accept the input as first parameter and it must return a string which will be used as delimiter. In both cases it cannot be found in `papa.BAD_DELIMITERS`. |  
| newline           | string                        | The newline sequence. Leave blank to auto-detect. Must be one of `\r`, `\n`, or `\r\n`. |
| quoteChar         | string                        | The character used to quote fields. The quoting of all fields is not mandatory. Any field which is not quoted will correctly read. |
| header            | boolean                       | If true, the first row of parsed data will be interpreted as field names. An array of field names will be returned in meta, and each row of data will be an object of values keyed by field name instead of a simple array. Rows with a different number of fields from the header row will produce an error. Warning: Duplicate field names will overwrite values in previous fields having the same name. |
| dynamicTyping     | boolean                       | If true, numeric and boolean data will be converted to their type instead of remaining strings. Numeric data must conform to the definition of a decimal literal. European-formatted numbers must have commas and dots swapped. If also accepts an object or a function. If object it's values should be a boolean to indicate if dynamic typing should be applied for each column number (or header name if using headers). If it's a function, it should return a boolean value for each field number (or name if using headers) which will be passed as first argument. |
| preview           | number                        | If > 0, only that many rows will be parsed. |
| encoding          | string                        | The encoding to use when opening local files. If specified, it must be a value supported by the [FileReader API](https://developer.mozilla.org/en/docs/Web/API/FileReader). |
| worker            | boolean                       | Whether or not to use a worker thread. Using a worker will keep your page reactive, but may be slightly slower. Note that worker option is only available when parsing files and not when converting from JSON to CSV. For usage, please refer to [Using workers](https://github.com/Alberthaff/ngx-papaparse/wiki/Using-workers).
| comments          | string                        | A string that indicates a comment (for example, "#" or "//"). When Papa encounters a line starting with this string, it will skip the line. |
| download          | boolean                       | If true, this indicates that the string you passed as the first argument to `papa.parse()` is actually a URL from which to download a file and parse its contents. |
| skipEmptyLines    | boolean                       | If true, lines that are completely empty will be skipped. An empty line is defined to be one which evaluates to empty string. |
| fastMode          | boolean                       | Fast mode speeds up parsing significantly for large inputs. However, it only works when the input has no quoted fields. Fast mode will automatically be enabled if no " characters appear in the input. You can force fast mode either way by setting it to true or false. |
| withCredentials   | boolean                       | A boolean value passed directly into XMLHttpRequest's "withCredentials" property. |


## Unparse
| Option            | Type                          | Explanation   |
| ----------------- | ----------------------------- | ------------- |
| quotes            | boolean                       | Add quotes between all values.  |  
| quoteChar         | string                        | The character to be used as quote character, default `"`. |
| delimiter         | string                        | The character to be used as delimiter, default `,`. |
| header            | boolean                       | Add header to file? |
| newline           | string                        | Newline character, default `\r\n`. |