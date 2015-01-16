If the application is being served by [zygo-server](github.com/bubblyworld/zygo-server) then this initialisation step is handled for you. Otherwise it is necessary to run these functions yourself before making use of the router.

* `zygo._setInitialState(state)`  
Required. Sets the application state, `zygo.state` to the passed state object.

* `zygo._setRoutes(routes)`  
Required. Sets the application routes, `zygo.routes` to the passed routes object. See the links on the right for the format of the routes object.

* `zygo._addLinkHandlers()`  
Optional. Run this if you want relative anchor tags to cause route changes rather than refresh the page if they correspond to valid routes.