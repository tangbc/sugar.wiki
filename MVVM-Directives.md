##MVVM 指令系统
<u>**以下所有指令的使用都可以在 [jsfiddle](https://jsfiddle.net/tangbc/t4b9r4np/15/) 进行预览或修改测试**</u>

### v-el
* 说明：

	将指令所在的节点注册到数据模型对象中，方便通过 `$els` 访问这个元素

* 示例：

  ```html
  <div v-el="elm"></div>
  ```
  ```javascript
  vm.$data.$els.elm.textContent = 'hello mvvm~';
  ```


### v-text
* 说明：

	更新元素的 `node.textContent` 在元素标签内部使用 `{{field}}` 也将编译为一个 `v-text` 指令，可存在前缀和后缀

* 示例：

  ```html
  <h1 v-text="title"></h1>
  <h2>The title is: {{title}}.</h2>
  ```

### v-html
* 说明：

	更新元素的 `node.innerHTML` 在元素标签内部使用 `{{{html}}}` 也将编译为一个 `v-html` 指令，注意的是替换的内容不会进行数据绑定，`{{{html}}}` 只能包含在元素节点内，不能存在前缀或者后缀文本如: `<p>***{{html}}***</p>`

* 示例：
	```html
	<div v-html="html"></div>
	<div>{{{html}}}</div>
	```

### v-show
* 说明：

	根据指令的值（Boolean）来切换显示/隐藏元素的 `style.display` 值，隐藏统一设为 `none` 由隐藏变更为显示状态的时候如果元素有行内样式设置了 `display` 的显示值将自动切换回原来的行内值，切换过程仍旧在文档中保留该元素，`v-show` 可以添加一个 `v-else` 兄弟节点进行 toggle 切换

* 示例：
	```html
	<h1 v-show="isShowTitle">big title</h1>

	<div v-show="isShowGreet">how are you?</div>
	<div v-else>I am fine 3q</div>
	```

### v-if
* 说明：

	根据指令的值（Boolean）切换渲染元素，在切换时元素及它的数据绑定将会被销毁或重建，切换过程将会从文档移除该元素的所有子节点，`v-if` 也可以添加一个 `v-else` 兄弟节点进行 toggle 切换

* 示例：与 `v-show` 用法相同

### v-else
* 说明：

	见 `v-show` 与 `v-if` 的说明，注意的是 `v-else` 前一兄弟元素必须有 `v-if` 或 `v-show`

### v-model
* 说明：

	在表单控件上实现双向绑定，只能够在`input[type=text, password, radio, checkbox]` `select` 和 `textarea` 元素上使用

* 示例：见下面示例

### v-model for text & textarea
* 示例：

	```html
	<h1 v-text="title"></h1>
	<input type="text" v-model="title">
	<textarea v-model="title"></textarea>
	```

	text 和 textarea 都会通过监听元素 `input` 和 `change` 事件来实现数据同步。如果不需要在 `input` 中同步数据，而是在 `change` 中同步数据的情况可以增加一个 `lazy` 参数实现；如果需要 `input` 事件有延迟更新，可以通过 `debounce` 参数设置一个延迟时间：

	```html
	<!-- 只有在 change 失去焦点时才会更新 model -->
	<input type="text" v-model="title" lazy>
	<!-- 在每个输入后的 500ms 才会更新 model -->
	<input type="text" v-model="desciption" debounce="500">
	```

### v-model for radio
* 示例：

	```html
	<label>
		<input type="radio" v-model="sex" value="boy"> 男生
	</label>
	<label>
		<input type="radio" v-model="sex" value="girl"> 女生
	</label>
	<br/>
	<div>Selected: {{sex}}</div>
	```

	默认的绑定数值都默认是 `String` 类型的：
	```html
	<label>
		<input type="radio" v-model="sel" value="1"> Radio
	</label>
	```
	```javascript
	vm.get('sel') === '1' // true
	```

	如果希望数据模型中的值为 `Number` 类型，只需要在表单加上 `number` 属性即可：
	```html
	<label>
		<input type="radio" v-model="sel" value="1" number> Radio
	</label>
	```
	```javascript
	vm.get('sel') === 1 // true
	```


### v-model for checkbox
* 示例：

	单个 checkbox 绑定一个布尔值：
	```javascript
	isCheck: true
	```
	```html
	<label>
		<input type="checkbox" v-model="isCheck"> Checked
	</label>
	<br/>
	<div>Selected: {{isCheck}}</div>
	```

	多个 checkbox 绑定一个数组：
	```javascript
	phones: ['apple', 'mzx']
	```
	```html
	<label>
		<input type="checkbox" value="apple" v-model="phones"> 苹果
	</label>
	<label>
		<input type="checkbox" value="xmi" v-model="phones"> 小米
	</label>
	<label>
		<input type="checkbox" value="mzx" v-model="phones"> 魅族
	</label>
	<br/>
	<div>Selected: {{phones}}</div>
	```

	**同样的，需要数据模型转换为 `Number` 类型的只需加上 `number` 属性即可，参见 `v-model for radio`**

### v-model for select
* 示例：

	单选绑定到一个指定的 value：
	```javascript
	selected: 'apple'
	```
	```html
	<select v-model="selected">
		<option value="apple">苹果</option>
		<option value="xmi">小米</option>
		<option value="mzx">魅族</option>
	</select>
	<span>Selected: {{selected}}</span>
	```

	多选绑定到一个数组：
	```javascript
	selected: ['apple', 'mzx']
	```
	```html
	<select v-model="selected" multiple>
		<option value="apple">苹果</option>
		<option value="xmi">小米</option>
		<option value="mzx">魅族</option>
	</select>
	<span>Selected: {{selected}}</span>
	```

	**同样的，需要数据模型转换为 `Number` 类型的只需加上 `number` 属性即可，参见 `v-model for radio`**

### v-bind
* 说明：

	动态地绑定一个或多个 `attribute` 包括 `class` 、 `style` 以及其他属性，原有的非指令属性也将保留

* 示例：

	绑定单个：
	```html
	<div v-bind:id="vid"></div>
	```

	绑定多个属性的 JSON 结构：
	```html
	<div v-bind="{'id': vid, 'data-id': vdid, 'class': classObject, 'style': styleObject}"></div>
	```

### v-bind:class
* 示例：

	绑定 `class` 到一个字段，通过 vm.$data.cls = 'class-a' 切换 classname：
	```html
	<div class="static" v-bind:class="cls"></div>
	```

	绑定 `class` 到一个数组：
	```javascript
	{
		'classA': 'oneClass',
		'classB': 'twoClass'
	}
	```
	```html
	<div v-bind:class="[classA, classB]"></div>
	```

	绑定 `class` 到一个对象，键名作为 classname，键值作为是否添加的布尔值：
	```javascript
	'classObject': {
		'class-a': true,
		'class-b': false
	}
	```
	```html
	<div v-bind:class="classObject"></div>
	```

	绑定多个 `class` 的 JSON 结构：
	```html
	<div v-bind:class="{'class-a': isA, 'class-b': isB}"></div>
	```

### v-bind:style
* 示例：

	绑定 `style` 到一个对象，键名作为 `property` 键值作为 `value` ：
	```javascript
	'styleObject': {
		'display': 'none',
		'padding': '10px'
	}
	```
	```html
	<div v-bind:style="styleObject"></div>
	```

	绑定 `style` 的 JSON 结构：
	```html
	<div v-bind:style="{'display': vdsp, 'border': vbrd, 'padding': vpd}"></div>
	```

### v-on
* 说明：

	为元素绑定事件。事件的绑定方式是 `addEventListener` 支持4种事件修饰符：只在当前元素触发 `.self` 、 阻止冒泡 `.stop` 、 阻止默认事件 `.prevent` 和 使用捕获 `.capture` 可以指定事件回调的参数(默认为原生事件对象 e )，比如 `$event` 替换为 e

	`v-on` 还支持为键盘指定键值来限定触发事件，只需在事件后面加上指定的 `keyCode` 即可

* 示例：

	使用事件修饰符：
	```html
	<div class="outSide" v-on:click.self="clickOutside">
		<p class="inSide" v-on:click.stop="clickInside">
			<input type="checkbox" v-on:click.stop.prevent="clickCheckbox"> 点击不会勾上也不会冒泡
		</p>
	</div>
	```

	传参数：
	```html
	<button v-on:click="clickBtn($event, 123, 'abc')"></button>
	```

	一次绑定多个事件：
	```html
	<button v-on="{'click': clickBtn, 'mouseover': overBtn(123, $event， 'abc')}"></button>
	```

	指定按下 enter 键触发
	```html
	<input type="text" v-on:keyup.13="pressEnter"/>
	```

	在 `v-for` 中支持将绑定事件指定为一个删除事件 `$remove` 标识来删除列表选项（注：`$remove` 标识只能用于 `v-for` 循环作用域中）
	```html
	<ul>
		<li v-for="item of items">
			<span v-on:click="$remove"></span>
		</li>
	</ul>
	```

### v-for
* 说明：

	构建基于源数据重复的动态列表，语法为: `alias in/of iterator` 支持 `push, pop, shift, unshift, splice, sort, reverse` 数组操作，支持下标操作，支持内嵌指令，嵌套 v-for ，在循环作用域内 `$index` 用在其他指令将会替换为当前选项的下标（Number）

	列表数组操作中 `push, pop, shift, unshift, splice` 会进行差异比对尽量少的 dom 操作来更新列表视图（部分更新），而 `sort, reverse` 以及替换整个数组时将会重新编译整个 vfor 循环列表（暂时没做片段缓存）

	另外，观察数组添加了两个变异方法: `$set(index, value)`（对应的 dom 片段会销毁并重新构建）和 `$remove(item)` 方便数组的设值和删除

	需要注意的是，应用了 `v-for` 指令的节点如果含有其他指令，则优先编译 `v-for` 指令

* 示例：

	循环及嵌套循环：
	```javascript
	items: [
		{
			'text': 'aaa',
			'sps': [
				{'text': 'aaa111'},
				{'text': 'aaa222'}
			]
		},
		{
			'text': 'bbb',
			'sps': [
				{'text': 'bbb111'},
				{'text': 'bbb222'}
			]
		}
	]
	```
	```html
	<ul>
		<li v-for="item in items">
			<b v-text="item.text"></b>
			<span v-for="sp in item.sps">
				<i v-text="sp.text"></i>
				<i v-text="item.text"></i>
			</span>
		</li>
	</ul>
	```

	动态的 option 的 select 表单：
	```html
	<select v-model="selected">
		<option v-for="option in options" v-bind:value="option.value">
			{{ option.text }}
		</option>
	</select>
	```

	`$set` 的用法：
	```javascript
	vm.items.$set(1, {'text': 'aaa'});
	```

	`$remove` 的用法（当需要删除循环选项时这个方法最好用）：
	```html
	<ul>
		<li v-for="item in items">
			<span v-on:click="eventRemove(item)">×</span>
		</li>
	</ul>
	```
	```javascript
	eventRemove: function(item) {
		vm.items.$remove(item);
	}
	```


### v-pre
* 说明

	跳过编译这个元素和它的所有子元素，跳过大量没有指令的节点可以提高编译的速度。

* 示例

	```html
	<div v-pre>{{ this will not be compiled }}</div>
	```


### v-cloak
* 说明

	提供一个标记编译状态的指令，与 CSS 一起使用可以在编译到达之前隐藏文本的 mustache 标记，该指令不做任何事，直到编译到这个元素才移除该指令。

* 示例
	```css
	[v-cloak] {
		display: none;
	}
	```

	```html
	<div v-cloak>
		{{ title }}
		div will not show before compile!
	</div>
	```


### v-custom
* 说明

	自定义指令，该指令支持在配置中指定刷新函数来实现特定的功能，刷新函数会在指令初始化时调用一次，如果指令的依赖发生变化，该刷新函数会再次被调用。（定义指令名称时需要格外注意的是：元素属性会自动将大写字母转成小写字母）

* 示例（利用自定义指令实现字符串自动重复 3 次的功能）
	```html
	<div id="demo">
		<span v-custom:repeat_text="text"></span>
	</div>
	```
	```javascript
	var mvvm = new MVVM({
		'view': document.querySelector('#demo'),
		'model': {
			'text': 'abc'
		},
		'customs': {
			// 刷新函数的作用域为指令的解析实例
			// this.el 为指令所在的元素节点
			// 参数 initOrNewVal 为解析初始值或依赖变更后的新值
			'repeat_text': function refreshFunc (initOrNewVal, oldVal) {
				// es6 String.repeat(times) https://github.com/DrkSephy/es6-cheatsheet#repeat-
				this.el.textContent = initOrNewVal.repeat(3);
			}
		}
	});
	```
	最终解析结果为：
	```html
	<div id="demo">
		<span>abcabcabc</span>
	</div>
	```