When complie a template, you can pass the `customTag` option to set your custom tag parser.

Example:

```javascript
var ast = tinyliquid.compile('{% say_hello name %}', {
  customTag: {
    say_hello: function (context, name, body) {
      // the first argument is the current parser context, different with tinyliquid.newContext()
      // the second argument is the current tag name, in this example is "say_hello"
      // the third argument is the tag content, in this example is "name"
      // use context.astStack.push(ast) to add the results to the AST tree
      // so we can convert the custom tag to the base tag template,
      // and use tinyliquid.parse() to get the results
      var ast = tinyliquid.parse('Hello, {{' + body.trim() + '}}!');
      context.astStack.push(ast);
    }
  }
});

var context = tinyliquid.newContext();
context.setLocals('name', 'world');
tinyliquid.render(ast, context, function (err) {
  if (err) console.error(err);
  console.log(context.getBuffer());  // will output "Hello, world!"
});
```