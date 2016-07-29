## 组件定义与创建

定义一个视图组件只要基于 `sugar.Component` 继承出来就可以了：

```javascript
var sugar = require('dist/sugar.min');

var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'class' : 'my-comp',
			'target': document.body,
			'html'  : '<h1>This is a component</h1>'
		});
		this.Super('init', arguments);
	},
	viewReady: function () {
		// 组件渲染完毕
	}
});
```

`MyComponent` 只是一个通用组件的定义，要添加到页面中则需要用 `sugar.core.create` 将 `MyComponent` 实例化：

```javascript
var component = sugar.core.create('my-component', MyComponent);
```

生成实例后的组件：

```html
...
<body>
	<div class="my-comp">
		<h1>This is a component</h1>
	</div>
</body>
...
```

`sugar.Component` 是最基础的组件模块，定义了一个空的 DOM 元素（div），和丰富的可拓展的属性和方法，实际上直接用 `sugar.Component` 即可创建一个空的视图组件：

```javascript
sugar.core.create('empty-component', sugar.Component, {
	'target': document.body
});
```
```html
...
<body>
	<div></div>
</body>
...
```
实例化后只有一个空的 div（组件默认的元素标签），这样其实没有任何用处，所以应该通过 sugar.Component.extend 来定义需要实现业务逻辑的视图组件


### 组件的基础方法和参数

`init` 是组件定义必须的一个方法，该方法通过定义配置参数实现组件形态和初始数据的定义，`sugar.Component` 预定义的参数有：

```javascript
{

	'target'  : null,       // 组件目标容器
	'replace' : false,      // 组件是否替换目标容器
	'tag'     : 'div',      // dom 元素的标签
	'class'   : '',         // 元素的 class
	'css'     : null,       // 元素的 css
	'attr'    : null,       // 元素的 attr
	'html'    : '',         // 视图布局内容
	'template': '',         // 静态模板 uri
	'tplParam': null,       // 模板拉取请求参数
	'model'   : null,       // mvvm 数据模型对象
	'childs'  : null,       // 子组件注册对象
	'cbRender': 'viewReady' // 视图渲染完成后的回调函数
}
```

可以在定义组件时通过这些参数来定义组件的不同形态


`viewReady` 方法将会在组件视图全部渲染完成后调用
