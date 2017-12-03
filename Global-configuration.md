Global options are added in the module where PapaParseModule is imported.

You add them as a provider:
```javascript
import { PapaParseGlobalConfig, PapaParseModule } from 'ngx-papaparse';

@NgModule({
  imports: [
    PapaParseModule
  ],
  providers: [
    {
      provide: 'PapaParseGlobalConfig',
      useValue: <PapaParseGlobalConfig> {
        workerScriptPath: 'assets/papaparse.min.js'
      }
    }
  ],
  ...
})
export class AppModule { }
```

## Available global options

| Option            | Type                          | Explanation   |
| ----------------- | ------------ | ------------- |
| workerScriptPath  | string       | Path for the papaparse.min.js script. Only used when [using workers](https://github.com/Alberthaff/ngx-papaparse/wiki/Using-workers). |  