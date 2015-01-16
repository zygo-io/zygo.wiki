The routes object is what is passed to `zygo._setRoutes()` during the initialisation step. You can get a reference to the active routes object with `zygo.routes`. The routes object has the following format:

``` javascript
{
  '/some/path'     : ['some/handler', 'another/handler'],
  '/some/[:option] : 'yet/another',
  ...
}
```

The route paths are matched using the [url-pattern](github.com/snd/url-pattern) module, so anything that works there works here. The handler strings are given as paths to the handler modules. See the JSPM documentation for information on the module paths.