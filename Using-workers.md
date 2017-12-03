Papa Parse supports web-workers. However, since Angular compiles everything into chunks and lazyloads it, Papa Parse can't load the library from the worker out-of-the-box.

In order for the web-workers to work, we must add papaparse.min.js as an asset, so the web-worker can load the library.

Luckily, Angular CLI can do this automatically. Add following to your `assets` in your `.angular-cli.json`:

```json
{
    "glob": "**/papaparse.min.js",
    "input": "../node_modules/papaparse",
    "output": "./assets"
}
```


This will copy `papaparse.min.js` to `dist/assets` when building the application. Feel free to change the path within `dist`.



Next we must tell ngx-papaparse where the `papaparse.min.js` file is located once the app has been deployed. 

Add following to your `AppModule` or the module where you have imported PapaParseModule:
```javascript
{
    provide: 'PapaParseGlobalConfig',
    useValue: <PapaParseGlobalConfig> {
        workerScriptPath: 'assets/papaparse.min.js'
    }
}
```

You should now be able to use workers.