The `papa.unparse()` function can either parse synchronously:

```javascript
console.log("Result:", papa.unparse(data,config));
```

or asynchronously:

```javascript
papa.unparse(data, {
    complete: result => console.log(result)
});
```

Following example converts an array to CSV.
```javascript
import { Component } from '@angular/core';
import { PapaParseService } from 'ngx-papaparse';

@Component({
  ...
})
export class AppComponent {
    constructor(private papa: PapaParseService) {
        let data = ["hello","world"];
        let options = {
            complete: (results, file) => {
                console.log('Unparsed: ', results, file);
            }
            // Add your options here
        };
        
        this.papa.unparse(data,options);
    }
}
```
