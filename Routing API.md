When initialisation is done and dusted, you can control the router through the following three functions.

* `zygo.route('route/path'[, requestHeaders])`  
Matches the given route path with against the routes defined in `zygo.routes`. These can be initialised with `zygo._setRoutes`. If a route is matched, the route's handlers and run and the resolved component then rendered. If no route is matched, the router falls back to the `default` route. If this doesn't exist, an error is thrown.  
<p>
When the handlers of the matched/default route resolve, `zygo.state.route` is set to:
<p>
``` javascript
{
  title: /* title resolved by the handlers */,
  component: /* component resolved by the handlers */,

  path: /* path passed to zygo.route() */,
  handlers: /* array of handlers run by route */,
  options: /* options matched in routes like: /post/[:id] */,
  headers: /* headers passed to zygo.route() */,
  method: /* request method, defaults to GET for the client */
};
```

* `zygo.pushState('route/path'[, requestHeaders])`  
Matches the route, runs the route handlers and sets `zygo.state.route` much like `zygo.route`, only `zygo.pushState` doesn't render the resolved component. Useful if you want fine control over the router's state independent of what is being rendered.  
<p>
For instance, in your app you may want different "routes" to correspond to positions on a single "page" component, rather than separate components to be rendered.

* `zygo.refresh()`  
Re-renders the current active route listed in `zygo.state.route`. Useful if you have modified the application state in `zygo.state` and wish to reflect this to the user.
