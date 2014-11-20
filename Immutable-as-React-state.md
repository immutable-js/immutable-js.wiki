This is a trivial example of using Immutable structures as React state.

Note that replaceState() must be used instead of setState(), as setState expects
an object literal and will merge it (Object.assign) with the previous state.
replaceState() is a simple swap.

Try this out in this [gist](http://requirebin.com/?gist=e3673062232a500f1ecb).

```js
var React = require('react');
var Immutable = require('immutable');

var Component = React.createClass({
  
  getInitialState: function() {
    return Immutable.Map({count:0});
  },
  
  handleClick: function() {
    this.replaceState(this.state.update('count', v => v + 1));
  },
  
  render: function() {
    return (
      <div onClick={this.handleClick} style={{background: '#eee', padding: 20}}>
        {this.state.get('count')}
      </div>
    );
  }
  
});

React.render(<Component />, document.body);
```