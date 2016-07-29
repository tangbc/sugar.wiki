## 组件的继承

在 `sugar.js` 中，最基础的视图组件为 `sugar.Component` 所有的组件都是通过类式继承来实现定义的

```javascript
var MyComponent = sugar.Component.extend({
	init: function (config) {
		config = this.cover(config, {
			// 在这里配置组件的参数
		});
		this.Super('init', arguments);
	}
});
```

以上是定义一个视图组件最基本的“套路”，关于继承有两个关键字需要注意的 `extend` 和 `Super`


**extend**


`extend` 方法是组件的继承方法，`MyComponent` 是继承于 `sugar.Component` 的组件，`MyComponent` 也拥有继承方法 `extend` ，所以 `MyComponent` 也可以作为一个基础组件类来继承出其他组件：

```javascript
var MyComponent2 = MyComponent.extend({
	init: function (config) {
		this.Super('init', arguments);
	}
	// 在这里可以选择性的新增属性或方法去完成 MyComponent 以外功能需求
	// 同时 MyComponent 最初定义的方法和功能仍然存在，除非在这里被重写
	// 不管新增或者被重写与否，原来的 MyComponent 不受任何影响
});

// 可以无限继承下去
var MyComponent3 = MyComponent2.extend({
	init: function (config) {
		this.Super('init', arguments);
	}
});

var MyComponent4 = MyComponent3.extend({
	init: function (config) {
		this.Super('init', arguments);
	}
});

// ...
```


**Super**


在组件内部调用 `this.Super` 的作用是调用指定父类的方法，以上在组件的 `init` 方法内调 `this.Super('init', arguments)` 的作用就是调用父类的 `init` 方法并传入自定义的配置，从而实现组件的渲染和构建，如果是多层继承关系也会进行逐层父类的调用（最终都会调用到 `sugar.Component` 的 `init` 方法）


组件视图的渲染细节已经全部在 `sugar.Component` 的 `init` 方法中去实现和完成，这就是为什么在定义组件的时候只需要简单的配置参数和定义初始状态和数据，完全不必去关心组件的构建细节。