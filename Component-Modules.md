A component module must default export a react class representing the component to be rendered. When the component is rendered, the application state (`zygo.state`) is passed as component props (`this.props`).

An example of a component module:
``` javascript
// app/component.jsx
import React from 'react';

export default React.createClass({
  render: function() {
    return (
      <div> 
        <h5> Yesterday </h5>
        <div> All my troubles seemed so far away. </div>
      </div>
    );
  }
});
```