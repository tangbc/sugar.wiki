`mvvm.js` 是一个非常轻量的 mvvm 库（仅 28kb）， **`mvvm` 对 `sugar` 没有任何依赖**，指令系统功能齐全，能满足基本的 mvvm 模式开发需求。


### 支持的指令列表：

* [v-el](/tangbc/sugar/wiki/MVVM-Directives#v-el) _DOM 元素注册索引_
* [v-text](/tangbc/sugar/wiki/MVVM-Directives#v-text) _文本填充_
* [v-html](/tangbc/sugar/wiki/MVVM-Directives#v-html) _布局填充_
* [v-show](/tangbc/sugar/wiki/MVVM-Directives#v-show) _控制元素显示/隐藏_
* [v-if](/tangbc/sugar/wiki/MVVM-Directives#v-if) _控制元素内容渲染_
* [v-else](/tangbc/sugar/wiki/MVVM-Directives#v-else) _v-show, v-if 的 else 板块_
* [v-model](/tangbc/sugar/wiki/MVVM-Directives#v-model) _双向数据绑定_
	* [text & textarea](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-text--textarea)
	* [radio](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-radio)
	* [checkbox](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-checkbox)
	* [select](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-select)
* [v-bind](/tangbc/sugar/wiki/MVVM-Directives#v-bind) _属性绑定_
	* [class](/tangbc/sugar/wiki/MVVM-Directives#v-bindclass)
	* [style](/tangbc/sugar/wiki/MVVM-Directives#v-bindstyle)
* [v-on](/tangbc/sugar/wiki/MVVM-Directives#v-on) _事件绑定_
* [v-for](/tangbc/sugar/wiki/MVVM-Directives#v-for) _循环列表_
* [v-pre](/tangbc/sugar/wiki/MVVM-Directives#v-pre) _跳过编译_
* [v-cloak](/tangbc/sugar/wiki/MVVM-Directives#v-cloak) _编译到达状态_
* [v-custom](/tangbc/sugar/wiki/MVVM-Directives#v-custom) _自定义指令_
* [v-once](/tangbc/sugar/wiki/MVVM-Directives#v-once) _禁用数据绑定指令_
* [v-hook](/tangbc/sugar/wiki/MVVM-Directives#v-hook) _v-if/v-for 节点更新钩子函数_

指令名称采用 `v-` 的缩写主要是因为 `v` 是 `view` 的首字母，代表着视图指令，还有就是，我也是个 Vue 粉 :-) ，虽然指令名称、功能和使用方法都和 Vue 很相似，但是实现的细节有很大不同。


### 实例化 MVVM

```javascript
/*
 * <必选>  view      接受一个 DOM 元素，作为编译的目标元素
 * <必选>  model     接受一个对象作为数据模型，字段不能包含*字符（会被解析成乘号）
 * <可选>  computed  接受一个对象作为计算属性的声明，属性对应的必须是一个有返回值的取值函数
 * <可选>  methods   接受一个对象作为 v-on 事件函数的声明
 * <可选>  watches   接受一个对象作为批量 watch 的 callback 函数声明
 * <可选>  watchAll  接受一个函数作为整个 model 变化的回调
 * <可选>  customs   接受一个对象作为自定义指令刷新函数的声明
 * <可选>  hooks     接收一个对象作为 v-if/v-for 节点更新的钩子函数声明
 * <可选>  context   接受一个 v-on 事件、watches 回调函数和 watchAll 的 this 指向的执行上下文，如不指定则为 model
 * <可选>  lazy      接受一个布尔值告诉 MVVM 是否进行手动编译目标元素
 */
let vm = new MVVM({
	view: element,
	model: {
		a: 1,
		title: 'xxdk',
  		items: []
	},
	computed: {
		b: function () {
			// this 指向 model
			return this.a + 1;
		}
	},
	methods: {
		vmClick: function () {
			// this 为 context 字段指定的上下文，未指定则为 model
		}
	},
	watches: {
		// 简单 watch 直接传一个 callback 函数即可
		title: function () {
			// this 为 context 字段指定的上下文，未指定则为 model
		},
		// deep watch 传一个对象指定 handler 和 deep 参数
		items: {
			handler: function (newVal, oldVal, fromDeep) {
				// this 为 context 字段指定的上下文，未指定则为 model
			},
			deep: true
		}
	},
	watchAll: function (param, newVal, oldVal) {
		// this 为 AppEdit 模块本身
		// param.path 为变化值的访问路径
		// param.action 数组操作的参数
	},
	customs: {
		selfdir: function (initOrNewValue, oldVal) {
			// this 指向指令对象, this.el 指向该自定义指令所在的元素节点
		}
	},
	hooks: {
		afterAppend: function (el, index, guid) {
			// 当用在 v-for 时，el 是每一段列表选项，index 是下标 guid 是有 vfor 内部生成的一段选项唯一 id
		},
		beforeRemove: function (el, isElse) {
			// 当用在 v-if 时，el 是 if 节点，isElse 是否是 else 板块
		}
	},
	context: this // methods 和 watches 中的回调上下文
});
```

### 实例的方法与属性：

```javascript
vm.$data // 数据模型对象

// 返回整个数据模型（即 vm.$data）保持引用关系
vm.get();
// 返回单个数据，层级用 . 分隔表示
vm.get('title');

// 与 vm.get() 相同，只是返回数据模型的副本，不保持引用关系
vm.getCopy();

// 设置单个 vm 数据
vm.set('title', 'New title');
// 同时设置多个 vm
vm.set({
  'title': 'xxx',
  'items': [...]
});

// 重置单个 vm 为初始状态
vm.reset('title');
// 重置整个 vm 为初始状态
vm.reset();

// 实现对数据的观察，callback 参数返回 [newValue, oldValue, fromDeep, args]
// deep 为 true 时则会观察对象或数组深层的变化，比如 v-for 数组的所有子项的变化
vm.watch(expression, callback, deep);

// 手动挂载编译，当 lazy 为 true 或者后期需要重新编译时调用
vm.mount();

// 销毁函数，销毁数据对象和视图
vm.destroy();
```


---
> 下一篇：[MVVM 指令系统](/tangbc/sugar/wiki/MVVM-Directives)

