When complie a template, you can pass the `customTags` option to set your custom tag parser.

Example:

```javascript
var render = tinyliquid.compile('{% say_hello name %}', {
  customTags: {
    say_hello: function (context, name, body) {
      // the first argument is the current parser context, different with tinyliquid.newContext()
      // the second argument is the current tag name, in this example is "say_hello"
      // the third argument is the tag content, in this example is "name"
      // use context.astStack.push(ast) to add the results to the AST tree
      // so we can convert the custom tag to the base tag template => Hello, {{name}}!
      // and use tinyliquid.parse() to get the results
      var ast = tinyliquid.parse('Hello, {{' + body.trim() + '}}!');
      context.astStack.push(ast);
    }
  }
});

var context = tinyliquid.newContext();
context.setLocals('name', 'world');
render(context, function (err) {
  if (err) console.error(err);
  console.log(context.getBuffer());  // will output "Hello, world!"
});
```

This is the other example below:

```javascript
var tinyliquid = require('tinyliquid');

// custom tags parser
var customTags = {};
// Example:
// {% paginate posts by 30 %}
//   {% for post in posts %}{{post.title}}{% endfor %}
// {% endpaginate %}
customTags.paginate = function (context, name, body) {
  // Example:     body='posts by 30';
  // Convert to:  {% assign posts = 30 | query_posts_list: query_page %}
  var bs = body.split(/\s+/);
  var n = bs[0];
  var p = bs[2];
  var tpl = '{% assign ' + n + ' = ' + p + ' | query_' + n + '_list: query_page %}';
  context.astStack.push(tinyliquid.parse(tpl));
};
customTags.endpaginate = function (context, name, body) {
  // Do nothing.
};

var tpl = '{% paginate data by 30 %}' +
            '{% for item in data %}{{item}}{% unless forloop.last %},{% endunless %}{% endfor %}' +
          '{% endpaginate %}';
var render = tinyliquid.compile(tpl, {customTags: customTags});
var context = tinyliquid.newContext();
// we need a locals variable "query_page" and a filter "query_data_list"
// "query_page" is the current page number
// "query_data_list" use to get the data list
context.setLocals('query_page', 1);
context.setAsyncFilter('query_data_list', function (size, page, callback) {
  // the first argument is the page size
  // the second argument is the page number
  // do something to query the data...
  setTimeout(function () {
    var data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    callback(null, data);
  }, 100);
});
// now rendering
render(context, function (err) {
  if (err) console.error(err);
  console.log(context.getBuffer());  // will output "1,2,3,4,5,6,7,8,9,10"
});
```