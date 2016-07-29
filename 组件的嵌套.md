## 组件的嵌套

组件的嵌套/包含对解决复杂交互有很大的好处，`sugar` 支持命令式和声明式两种组件嵌套方式


### 命令式嵌套
组件的命令式嵌套实际上是调用模块 API 的 `create` 方法去实现子组件的创建/嵌套

```javascript
var AnOtherComponent = sugar.Component.extend({/**/});

var MyComponent = sugar.Component.extend({
	init: function () {
		this.Super('init', arguments);
	},
	viewReady: function () {
		// 用 create 方法创建子组件
		this.create('sub', AnOtherComponent, {
			'target': this.el // 子组件直接创建到当前组件容器内
		});

		// 用 getChild 获取子组件实例
		var sub = this.getChild('sub');
	}
});

sugar.core.create('mycomponent', MyComponent, {
	'target': document.body
});
```

组件的命令式嵌套只能用在组件渲染完毕（viewReady）之后，而且只能手动的去 create 子组件，这种方式适用于嵌套组件数目很少的情况。


### 声明式嵌套

为了解决命令式嵌套的不足，视图组件还支持声明式嵌套：

```javascript
var AnOtherComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'html': 'I am sub-component'
		});
		this.Super('init', arguments);
	}
});

var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'class': 'mycomp',
			'html': `
				<h1>title</h1>
				<SubComponentOne></SubComponentOne>
				<SubComponentTwo></SubComponentTwo>
			`,
			// 子组件注册对象
			'childs': {
				'SubComponentOne': AnOtherComponent,
				'SubComponentTwo': [AnOtherComponent, {'class': 'subcomp'}] // 可添加子组件配置参数
			}
		});
		this.Super('init', arguments);
	},
	viewReady: function () {
		var sub = this.getChild('SubComponentOne');
	}
});

sugar.core.create('mycomponent', MyComponent, {
	'target': document.body
});
```
结果：

```html
...
<body>
	<div class="mycomp">
		<h1>title</h1>
		<div>I am sub-component</div>
		<div class="subcomp">I am sub-component</div>
	</div>
</body>
...
```

以上在组件内部布局需要嵌套子组件的地方标记组件名称 `<SubComponentOne></SubComponentOne>`，然后通过配置参数 `childs` 定义嵌套组件的信息（组件类和配置参数等）


声明式嵌套的组件将会在外部的组件的渲染过程中同步创建，所以在 `viewReady` 之前，所有嵌套的组件已经创建完成
