Immutable.js provides a core set of data structures and APIs designed to be leveraged by other code. Often this is code within your own codebases, but there are also lots of excellent NPM modules designed to work well with Immutable.js

#### [transit-immutable-js](https://github.com/glenjamin/transit-immutable-js)

Transit is a serialisation format which builds on top of JSON to provide a richer set of types. It is extensible, which makes it a good choice for easily providing serialisation and deserialisation capabilities for Immutable's types.

#### [immutable-devtools](https://github.com/andrewdavey/immutable-devtools)

Inspecting Immutable.js collections in Chrome's Dev Tools is awkward. You only see the internal data structure, not the logical contents. Chrome supports custom "formatters" which tells Dev Tools how to display values in the Console. This means we can display Lists, Maps and other collections naturally.



(Note: this Wiki is editable. Do you maintain an Immutable.js companion module? List it here!)