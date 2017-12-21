To install ngx-papaparse, run:

    npm install ngx-papaparse --save

If you are using Angular 2 or 4, install ngx-papaparse 1.x, by running:

    npm install ngx-papaparse@1.2.5 --save

### Load the library in Angular
You can import the library in your app.module.ts or any other module.
```javascript
import { PapaParseModule } from 'ngx-papaparse';

@NgModule({
  ...
  imports: [
    ...
    PapaParseModule
  ]
})
```