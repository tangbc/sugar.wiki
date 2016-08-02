`mvvm.js` 是一个非常轻量的 mvvm 库， **`mvvm` 对 `sugar` 没有任何依赖**，指令系统功能齐全，能满足基本的 mvvm 模式开发需求。

`mvvm.js` 占了整个 `sugar` 的 80% ，源代码都放在 `src/mvvm/` 目录下：

* `index.js` mvvm 入口/构造函数
* `compiler.js` 指令编译模块
* `observer.js` 数据监测模块
* `parser.js` 指令解析基础模块
* `updater.js` 视图刷新模块
* `watcher.js` 数据订阅模块
* `src/mvvm/parsers/` 每个指令单独的解析模块目录

### 支持的指令列表：

* [v-el](/tangbc/sugar/wiki/MVVM-Directives#v-el)
* [v-text](/tangbc/sugar/wiki/MVVM-Directives#v-text)
* [v-html](/tangbc/sugar/wiki/MVVM-Directives#v-html)
* [v-show](/tangbc/sugar/wiki/MVVM-Directives#v-show)
* [v-if](/tangbc/sugar/wiki/MVVM-Directives#v-if)
* [v-else](/tangbc/sugar/wiki/MVVM-Directives#v-else)
* [v-model](/tangbc/sugar/wiki/MVVM-Directives#v-model)
	* [text & textarea](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-text--textarea)
	* [radio](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-radio)
	* [checkbox](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-checkbox)
	* [select](/tangbc/sugar/wiki/MVVM-Directives#v-model-for-select)
* [v-bind](/tangbc/sugar/wiki/MVVM-Directives#v-bind)
	* [class](/tangbc/sugar/wiki/MVVM-Directives#v-bindclass)
	* [style](/tangbc/sugar/wiki/MVVM-Directives#v-bindstyle)
* [v-on](/tangbc/sugar/wiki/MVVM-Directives#v-on)
* [v-for](/tangbc/sugar/wiki/MVVM-Directives#v-for)
* [v-pre](/tangbc/sugar/wiki/MVVM-Directives#v-pre)

指令名称采用 `v-` 的缩写主要是因为 `v` 是 `view` 的首字母，代表着视图指令，还有就是，我也是个 Vue 粉 :-) ，虽然指令名称、功能和使用方法都和 Vue 很相似，但是实现原理却是大相径庭的（当然 Vue 的实现更高效）


## 独立使用 MVVM
```javascript
/*
 * element 接受一个 DOM 元素，作为编译的目标元素 <必选>
 * model 接受一个对象作为数据模型，模型字段不能包含*字符 <必选>
 * context 接受一个 v-on 事件回调函数 this 指向的执行上下文 <可选>
 */
var vm = new MVVM(element, {
  'title': '初始标题',
  'items': []
}, context);

/*
 * vm 实例的属性和方法
 */
vm.$data 为数据模型对象

// 返回 初始标题
vm.get('title');
// 返回 整个数据模型（即 vm.$）保持引用关系
vm.get();

// 返回 初始标题
vm.getItem('title');
// 返回 整个数据模型的副本，不保持引用关系，会将私有属性和对象存取描述过滤掉
vm.getItem();

 // 设置单个 vm
vm.set('title', '新标题');
// 同时设置多个 vm
vm.set({
  'title': 'xxx',
  'items': [...]
});

// 重置单个 vm 为初始状态
vm.reset('title');
// 重置整个数据模型为初始状态
vm.reset();

// 实现对数据模型的观察 callback 参数返回 ['title', last, old]
// deep 为 true 时则会观察深层的变化，比如 v-for 数组的所有子项的变化
vm.watch('title', callback, deep);
```

指令的细节参看 [MVVM 指令系统](/tangbc/sugar/wiki/MVVM-Directives)