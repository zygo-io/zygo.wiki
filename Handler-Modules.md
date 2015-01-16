Handler modules must default export a function returning a promise. This function is run with two parameters - the `zygo.state` object and the `route` object being loaded. The promise must resolve to one of three things:

1. `undefined`  
Does nothing. Note that this *cannot* be used in the last handler in the route's handler list, as at least one of the handlers has to redirect or return a component to be rendered.

2. `{ component: 'some/component', title: 'page title' }`  
Causes the route running the handler to render the given component with the given page title. Any further handlers in the route's handler list are not run. The component is given as a path to the component's module.

3. `{ redirect: '/some/route' }`  
Causes the route running the handler to be redirected. Any further handlers in the route's handler list are not run.

An example of a handler file:
``` javascript
// handlers/handler.js
export default function(state, route) {
  let result = {
    component: 'app/eggman.jsx!',
    title: 'I am the Walrus'
  };

  return doSomeAjaxRequest()
    .then((data) => state.lyrics = data)
    .then(() => result);
};
```