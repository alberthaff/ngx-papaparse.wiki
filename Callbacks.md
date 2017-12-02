Options and callbacks are added as the second parameter in `papa.parse()` and `papa.unparse()`.

| Callback          | Parameters        | Explanation   |
| ----------------- | ----------------- | ------------- |
| beforeFirstChunk  | chunk             | A function to execute before parsing the first chunk. Can be used with chunk or step streaming modes. The function receives as an argument the chunk about to be parsed, and it may return a modified chunk to parse. This is useful for stripping header lines (as long as the header fits in a single chunk). |
| chunk             | results, parser   | A callback function, identical to step, which activates streaming. However, this function is executed after every chunk of the file is loaded and parsed rather than every row. Works only with local and remote files. Do not use both chunk and step callbacks together. For the function signature, see the documentation for the step function. |
| step              | results, parser   | Used when streaming large files. See [the official docs](http://papaparse.com/faq#streaming) for more information.
| complete          | results, file     | A function that is executed when parsing is complete.
| error             | error, file       | A callback to execute if [FileReader](https://developer.mozilla.org/en/docs/Web/API/FileReader) encounters an error. |