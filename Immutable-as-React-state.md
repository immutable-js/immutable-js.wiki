This is a trivial example of using Immutable structures as React state.

Note that replaceState() must be used instead of setState(), as setState expects
an object literal and will merge it ([`Object.assign`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)) with the previous state.
replaceState() is a simple swap.

Try this out in this [gist](http://requirebin.com/?gist=e3673062232a500f1ecb).

```js
var React = require('react');
var Immutable = require('immutable');

var Component = React.createClass({
  
  getInitialState() {
    return Immutable.Map({count:0});
  },
  
  handleClick() {
    this.replaceState(this.state.update('count', v => v + 1));
  },
  
  render() {
    return (
      <div onClick={this.handleClick}>
        {this.state.get('count')}
      </div>
    );
  }
  
});

React.render(<Component />, document.body);
```

A limitation with this approach is using a mixin which also provides `getInitialState`, then `Object.assign` is used to merge the results of all of the `getInitialState` implementations. Also, `replaceState` could potentially clobber the mixin's state. If a state-providing mixin is being used, then use the more verbose but safer single key state object:

```js
var React = require('react');
var Immutable = require('immutable');

var AMixin = {
  getInitialState() {
    return { a: "foo" };
  }
};

var Component = React.createClass({

  mixins: [AMixin],
  
  getInitialState() {
    return { data: Immutable.Map({count:0}) };
  },
  
  handleClick() {
    this.setState({ data: this.state.data.update('count', v => v + 1) });
  },
  
  render() {
    return (
      <div onClick={this.handleClick}>
        {this.state.data.get('count')}
      </div>
    );
  }
  
});

React.render(<Component />, document.body);
```

Another limitation is using ES6 classes to create components in React v0.13. In ES6 classes, `replaceState` is [not available](https://facebook.github.io/react/blog/2015/03/10/react-v0.13.html#deprecations). Furthermore, `replaceState` is [deprecated](https://github.com/facebook/react/issues/3236) and may be removed from further versions of React. There is [discussion about adding first class support](https://github.com/facebook/react/issues/3303) for Immutable Records and Maps in React component state. In the mean time, to use `setState` with Immutable structures, place the structure within a property of a regular JS object.
```js
this.setState({
  data: Immutable.Map({count: 0})
});
```