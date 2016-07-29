`sugar.js` 是一个用于开发前端模块化 UI 组件的轻量级 JavaScript MVVM 库/框架。

## 特点

* 体积轻量 API 简单

* 模块化/组件化前端工程

* 视图组件可复用、可继承，方便开发和维护

* 视图组件支持消息通信、组件嵌套、MVVM 和模板布局


## 引用方式

CMD
```javascript
var Sugar = require('path/to/sugar.min');
var MVVM = require('path/to/mvvm.min');
```

AMD
```javascript
require([
	'path/to/sugar.min',
	'path/to/mvvm.min'
], function (sugar, MVVM) {
   //
});
```

Global
```html
<script type="text/javascript" src="path/to/sugar.min.js"></script>
<script type="text/javascript" src="path/to/mvvm.min.js"></script>
<script type="text/javascript">
  var Component = Sugar.Component;
  var vm = new MVVM(element, model);
</script>
```


## 兼容性

不支持 IE8 及以下 (用了 `Object.defineProperty `和 `Object.create` 等较多 ES5 特性)


## 预览地址

jsfiddle:

* [mvvm](https://jsfiddle.net/tangbc/t4b9r4np/2/)
* [sugar](https://jsfiddle.net/tangbc/may7jzb4/6/)
