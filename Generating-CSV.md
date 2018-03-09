The `papa.unparse()` converts an array to CSV:

```javascript
import { Component } from '@angular/core';
import { PapaParseService } from 'ngx-papaparse';

@Component({
  ...
})
export class AppComponent {
    constructor(private papa: PapaParseService) {
        let data = ["hello","world"];
        console.log('Unparsed: ', this.papa.unparse(data,options));
    }
}
```
