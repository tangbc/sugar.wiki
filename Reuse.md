## 组件的复用

用 `sugar` 定义的组件都是一种组件“类”：

```javascript
// 定义组件
var MyComponent = sugar.Component.extend({/**/});
typeof MyComponent // function

// 生成组件实例
var component = sugar.core.create('aaa', MyComponent);
typeof component // object
```

MyComponent 是一个构造函数，生成组件的过程就是将组件的构造函数实例化，所以，任何定义的组件都是可复用的！因为只需要定义一个“组件类”，就可以生成 N 个功能完全相同且相互独立的组件实例


### 例子

```javascript
var ShowGreet = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'class': 'show-text',
			'html' : 'hello world!'
		});
		this.Super('init', arguments);
	}
});

// 生成 3 个实例
sugar.core.create('show1', ShowGreet, {
	'target': document.body
});

sugar.core.create('show2', ShowGreet, {
	'target': document.body
});

sugar.core.create('show2', ShowGreet, {
	'target': document.body
});
```

```html
...
<body>
	<div class="show-text">
		hello world!
	</div>
	<div class="show-text">
		hello world!
	</div>
	<div class="show-text">
		hello world!
	</div>
</body>
...
```