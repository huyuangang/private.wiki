# webpack

调试webpack代码：`node --inspect-brk ./node_modules/webpack/bin/webpack.js --config webpack.pro.js`

## 入口
* bin/webpack.js 命令行
* lib/webpack.js node执行入口

## 核心
webpack核心是一个插件调用库，几乎所有的功能都是通过插件注册，然后在不同的生命周期hook去触发调用注册的插件。

## 执行流程

1. 校验配置
2. 创建compiler，合并默认配置并挂在compiler上，compiler.options
3. 注册`NodeEnvironmentPlugin`插件，用于创建compiler的文件输入输出系统，在compiler.hooks.beforeRun执行
4. 注册配置的插件
5. 根据配置注册内置插件
6. compiler.run -> compiler.hooks.beforeRun【此时完成了上述初始化工作】 -> compiler.hooks.run【这个阶段做了什么？】 -> compiler.compile
7. compiler.compile() -> compiler.hooks.beforeCompile -> compiler.hooks.compile -> 创建compliation【触发compiler.hooks.thisCompilation、compiler.hooks.compilation】-> compiler.hooks.make -> compilation.finish -> compilation.seal -> compiler.hooks.compile -> compiler.hooks.shouldEmit -> 生成编译文件 -> compiler.hooks.emit -> compiler.hooks.done


从lib/webpack.js说起

```js
const webpack = (options, callback) => {

	// ... 省略代码，参数规范验证

	let compiler;
	if (Array.isArray(options)) {
		compiler = new MultiCompiler(
			Array.from(options).map(options => webpack(options))
		);
	} else if (typeof options === "object") {
                // 合并默认配置
		options = new WebpackOptionsDefaulter().process(options);

		compiler = new Compiler(options.context);
		compiler.options = options;
                //这里的apply和js中的apply不是一个东西，可以理解为执行插件
		new NodeEnvironmentPlugin().apply(compiler);
                // 执行自定义插件
		if (options.plugins && Array.isArray(options.plugins)) {
			for (const plugin of options.plugins) {
				if (typeof plugin === "function") {
					plugin.call(compiler, compiler);
				} else {
					plugin.apply(compiler);
				}
			}
		}
		compiler.hooks.environment.call();
		compiler.hooks.afterEnvironment.call();

                // 将部分options信息挂在compiler上，根据options注册内部插件
		compiler.options = new WebpackOptionsApply().process(options, compiler);
	} else {
		throw new Error("Invalid argument: options");
	}
	if (callback) {
		if (typeof callback !== "function") {
			throw new Error("Invalid argument: callback");
		}
		if (
			options.watch === true ||
			(Array.isArray(options) && options.some(o => o.watch))
		) {
			const watchOptions = Array.isArray(options)
				? options.map(o => o.watchOptions || {})
				: options.watchOptions || {};
			return compiler.watch(watchOptions, callback);
		}
		compiler.run(callback);
	}
	return compiler;
};
```
## WebpackOptionsApply
这个类是用于准备工作，根据options注册插件。这里只介绍跟主线有关的插件。

### EntryOptionPlugin
用于处理options.entry，最后是调用了MultiEntryPlugin、SingleEntryPlugin，主要是两个工作：
1. 在compiler.hooks.compilation阶段给compiler添加entry依赖工厂（模块编译器）
2. 在compiler.hooks.make阶段将entry添加到compilation的模块链上（初始依赖，从入口开始编译）
entry的编译流程：
在compiler.hooks.make阶段调用compilation.addEntry -> compilation._addModuleChain -> 调用buildModule -> NormalModule.build -> NormalModule.doBuild【生成编译后的代码、sourceMap】-> parser.parse【ast语法解析，通过生命周期触发amd、cmd等插件收集依赖】-> 



## 第一个核心compiler
首先可以看到
```js
class Compiler extends Tapable {}
```
Compiler继承于Tapable，Tapable是一个小型的库，主要用于插件注册和执行。
Compiler的执行主要从run函数开始，其他的初始化暂时不深究，先看run函数的代码：
```js
run(callback) {

	const onCompiled = (err, compilation) => {
		if (err) return finalCallback(err);

		if (this.hooks.shouldEmit.call(compilation) === false) {
			const stats = new Stats(compilation);
			stats.startTime = startTime;
			stats.endTime = Date.now();
			this.hooks.done.callAsync(stats, err => {
				if (err) return finalCallback(err);
				return finalCallback(null, stats);
			});
			return;
		}
                // 生成编译好的文件
		this.emitAssets(compilation, err => {
			if (err) return finalCallback(err);

			if (compilation.hooks.needAdditionalPass.call()) {
				compilation.needAdditionalPass = true;

				const stats = new Stats(compilation);
				stats.startTime = startTime;
				stats.endTime = Date.now();
				this.hooks.done.callAsync(stats, err => {
					if (err) return finalCallback(err);

					this.hooks.additionalPass.callAsync(err => {
						if (err) return finalCallback(err);
						this.compile(onCompiled);
					});
				});
				return;
			}

			this.emitRecords(err => {
				if (err) return finalCallback(err);

				const stats = new Stats(compilation);
				stats.startTime = startTime;
				stats.endTime = Date.now();
				this.hooks.done.callAsync(stats, err => {
					if (err) return finalCallback(err);
					return finalCallback(null, stats);
				});
			});
		});
	};

        // 触发beforeRun生命周期
	this.hooks.beforeRun.callAsync(this, err => {
		if (err) return finalCallback(err);

		this.hooks.run.callAsync(this, err => {
			if (err) return finalCallback(err);

			this.readRecords(err => {
				if (err) return finalCallback(err);

				this.compile(onCompiled);
			});
		});
	});
}
```

### 参考
[https://github.com/lihongxun945/diving-into-webpack](https://github.com/lihongxun945/diving-into-webpack)