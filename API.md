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

## The Context Instance

When you render the template, you need a context object. The context instance contains the data and filters for rendering. 

### 1. Create new context:

```javascript
// empty context
var context = tinyliquid.newContext();

// with initialized data
var context = tinyliquid.newContext({
  locals: {},       // optional, you can call context.setLocals() to add one by one
  syncLocals: {},   // optional, context.setSyncLocals()
  asyncLocals: {},  // optional, context.setAsyncLocals()
  filters: {},      // optional, context.setFilter
  asyncFilters: {}  // optional, context.setFilter
});

// clone from other context instance
var context = tinyliquid.newContext();
context.from(otherContext);
```

### 2. Methods

* **Set the locals variable** `context.setLocals(name, value)`

Example:

```javascript
context.setLocals('a', 123);
```

Template `a={{a}}` will output `a=123`

* **Set the locals variable, will get the value from call the function** `context.setSyncLocals(name, fn)`

Example:

```javascript
context.setSyncLocals('a', function (name, context) {
  // the first argument is "a"
  // the second argument is the current context instance
  return name + ':123';
});
```

Template `a={{a}}` will output `a=a:123`

* **Set the locals variable, will get the value from call the async function** `context.setAsyncLocals(name, fn)`

Example:

```javascript
context.setAsyncLocals('a', function (name, callback, context) {
  // the first argument is "a"
  // the secode argument is a callback function
  // the third argument is the current context instance
  setTimeout(function () {
    callback(null, name + ':123';
  }, 100);
});
```

Template `a={{a}}` will output `a=a:123`

* **Set the sync filter** `context.setFilter(name, fn)`

Example:

```javascript
context.setFilter('max', function (a, b, context) {
  // a and b is the filter arguments
  // the last argument is the current context instance
  return Math.max(a, b);
});
```

Template `max={{ 1 | max: 2 }}` will output ` max=2`

* **Set the async filter** `context.setAsyncFilter(name, fn)`

Example:

```javascript
context.setAsyncFilter('max', function (a, b, callback, context) {
  // a and b is the filter arguments
  // the last but one argument is a callback function
  // the last argument is the current context instance
  setTimeout(function () {
    callback(null, Math.max(a, b));
  }, 100);
});
```

Template `max={{ 1 | max: 2 }}` will output ` max=2`

* **Set the include file handler** `context.onInclude(fn)`

Example:

```javascript
context.onInclude(function (name, callback) {
  // the first argument is the file name, if the tag is "{% include "abc" %}" then name="abc"
  // you should resolve the file name firstly
  // the secode argument is a callback function
  // 1. read the file
  fs.readFile(resolveTemplatePath(name), 'utf8', function (err, text) {
    if (err) return callback(err);
    // 2. compile the template
    var ast = tinyliquid.compile(text);
    // 3. callback
    callback(null, ast);
  });
});
```

* **Get the template output buffer** `context.getBuffer()`

Example:

```javascript
var html = context.getBuffer();
console.log(html);
```

* **Returns the template output buffer, and clear** `context.getBuffer()`

Example:

```javascript
var html = context.clearBuffer();
console.log(html);
```

* **Get the locals value, this is useful in your custom tag** `context.fetchLocals(list, callback)`

Example:

```javascript
context.setLocals('a', 123);
context.setAsyncLocals('b', function (name, callback) {
  callback(null, 456);
});

// get single
context.fetchLocals('a', function (err, v) {
  if (err) throw err;
  console.log('a=%d', v);  // will output "a=123"
});

// get list
context.fetchLocals(['a', 'b'], function (err, v) {
  if (err) console.error(err);
  console.log('a=%d, b=%d', v[0], v[1]);  // will output "a=123, b=456"
});
```

* **Call the filter, this is useful in your custom tag** `context.callFilter(name, args, callback)`

Example:

```javascript
context.setAsyncFilter('max', function (a, b, callback) {
  callback(null, Math.max(a, b));
});

context.callFilter('max', [1, 2], function (err, v) {
  if (err) console.error(err);
  console.log('max=%d', v);  // will output "max=2"
});
```

## Custom Tag
