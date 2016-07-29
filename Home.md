## SUGAR

* 体积轻量 Api 简单

* 模块化/组件化前端工程

* UI 组件可复用、可继承，方便开发和维护

* 组件系统支持消息通信、组件嵌套、MVVM 和模板布局

* 两个独立的部分：sugar (实现组件系统) 和 mvvm (实现数据绑定 + 视图刷新)


## 引用方式

CMD:
```javascript
var Sugar = require('path/to/sugar.min');
var MVVM = require('path/to/mvvm.min');
```

AMD:
```javascript
require([
	'path/to/sugar.min',
	'path/to/mvvm.min'
], function (sugar, MVVM) {
   //
});
```

Global:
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


源文件:

* [sugar.js](http://tangbc.github.io/sugar/dist/sugar.js) （完整版）

* [sugar.min.js](http://tangbc.github.io/sugar/dist/sugar.min.js) （压缩版）

* [mvvm.js](http://tangbc.github.io/sugar/dist/mvvm.js) （完整版）

* [mvvm.min.js](http://tangbc.github.io/sugar/dist/mvvm.min.js) （压缩版）

