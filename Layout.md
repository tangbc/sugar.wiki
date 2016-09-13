## 组件布局

`sugar` 的组件布局有三种形式：字符串布局、外部模板布局和文档原有模板布局。


### 字符串布局

直接把布局字符串当做配置参数 `view` 的值传入即可：

```javascript
var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'view': '<h1>title</h1>'
		});
		this.Super('init', arguments);
	}
});
```

### 外部模板布局

将模板的静态文件地址放到配置参数 `template` 即可，`sugar` 内部使用 Ajax 请求模板地址，将返回的结果添加到布局中，另外，可以用 `tplParam` 来添加请求的参数：

```javascript
var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'template': 'path/to/component.html',
			'tplParam': {
				'ts': Date.now()
			}
		});
		this.Super('init', arguments);
	}
});
```
path/to/component.html 文件：

```html
<h1>title</h1>

```


## 文档原有模板

将组件的布局预先写在 `<body></body>` 中，然后在组件配置参数中指定 `target` 参数为组件布局的选择器即可：

```html
<body>
	<div id="app">
		<h1>title</h1>
	</div>
</body>
```
```javascript
var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'target': '#app'
		});
		this.Super('init', arguments);
	}
});
```

注意：这种组件布局形式适用于单个功能组件，这种布局形式的组件不支持复用和继承。


## 使用 MVVM 模式

MVVM 在 `sugar` 中是一个独立的功能库，实现数据绑定 + 视图刷新的功能，并支持计算属性。在组件内部使用 MVVM 只要指定数据模型字段参数 `model` 即可，此外还支持以下声明字段：

* 计算属性对象 `computed`
* 事件函数对象 `methods`
* 批量 watch 对象 `watches`
* 自定义指令刷新函数对象 `customs`

此外，`watches` 和 `methods` 中所有函数的上下文都会指向组件本身，具体的使用可参见 [MVVM 实例方法](/tangbc/sugar/wiki/MVVM)

```html
<body>
	<div id="app">
		<h1>{{ title }}</h1>
		<h2>{{ bookTitle }}</h2>
		<ul>
			<li v-for="item in items">
				{{ item.text }}
			</li>
		</ul>
	</div>
</body>
```
```javascript
var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			'target': '#app',
			'model': {
				'title': 'xxdk',
				'items': [
					{'text': 'aaa'},
					{'text': 'bbb'},
					{'text': 'ccc'}
				]
			},
			'computed': {
				'bookTitle': function () {
					// 计算属性必须为一个取值函数
					// 并且必须有计算属性的返回值
					// 取值函数的执行上下文(this)就是 model
					return "《" + this.title "》";
				}
			},
			'methods': {},
			'watches': {},
			'customs': {}
		});
		this.Super('init', arguments);
	}
});

sugar.core.create('my-component', MyComponent);
```
MVVM 编译后的结果：
```html
<body>
	<div id="app">
		<h1>xxdk</h1>
		<h1>《xxdk》</h1>
		<ul>
			<li>aaa</li>
			<li>bbb</li>
			<li>ccc</li>
		</ul>
	</div>
</body>
```

更多 MVVM 指令参考 [MVVM 指令系统](/tangbc/sugar/wiki/MVVM-Directives)
