# Quick Start


## 1. Parse your template: tinyliquid.parse(template, [options])

Will returns an array, the result can use in `tinyliquid.run` function.

Example:

```javascript
var tpl = tinyliquid.parse('Hello, {{name}}');
```


## 2. Create a new context: tinyliquid.newContext([options])

