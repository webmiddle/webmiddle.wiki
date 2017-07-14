## Evaluating a service ##

Instead of evaluating a virtual wrapping that service. Example:

```jsx
// BAD
evaluate(createContext(webmiddle), webmiddle.service("foo"));

// GOOD
const Foo = webmiddle.service("foo");
evaluate(createContext(webmiddle), <Foo />);
```