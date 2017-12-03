The `papa.parse()` function can either parse synchronously:

```javascript
console.log("Result:", papa.parse(data,config));
```

or asynchronously:

```javascript
papa.parse(data, {
    complete: result => console.log(result)
});
```

Following example converts CSV to an array.
```javascript
import { Component } from '@angular/core';
import { PapaParseService } from 'ngx-papaparse';

@Component({
  ...
})
export class AppComponent {

    constructor(private papa: PapaParseService) {
        let csvData = '"Hello","World!"';
        let options = {
            complete: (results, file) => {
                console.log('Parsed: ', results, file);
            }
            // Add your options here
        };
        
        this.papa.parse(csvData,options);
    }
}
```
