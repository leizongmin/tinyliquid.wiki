## Quick Start

### 1. Parse your template: tinyliquid.parse(template, [options])

Will returns an array, the result can use in `tinyliquid.run` function.

Example:

```javascript
var ast = tinyliquid.parse('Hello, {{name}}');
```

### 2. Create a new context: tinyliquid.newContext([options])

Will returns an object, the result can use in `tinyliquid.run` function.

Example:

```javascript
var context = tinyliquid.newContext({
  locals: {
    name: 'Lei'
  }
});
```

### 3. Render your template: tinyliquid.run(ast, context, callback)

Call `context.getBuffer()` to get the results.

Example:

```javascript
var ast = tinyliquid.parse('Hello, {{name}}');
var context = tinyliquid.newContext({
  locals: {
    name: 'Lei'
  }
});

tinyliquid.run(ast, context, function (err) {
  if (err) console.error(err);
  console.log(context.getBuffer());
  // will output: Hello, Lei
});
```

## The Context Object

