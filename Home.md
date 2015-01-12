# Learning Node.js

## node.js 常用工具集

- npm: Node.js包管理器
- n: Node.js多版本管理器
- node-inspector: Chrome式调试工具
- supervisor: 动态执行; 每次文件改变后重启node进程

### 安装方法:

```sh
# install npm ( if you use --without-npm while installing node.js )
curl http://npmjs.org/install.sh | sudo sh

# install n, node-inspector, supervisor
sudo npm install -g n
sudo npm install -g node-inspector
sudo npm install -g supervisor
```

### Using npm

#### 用npm安装node.js包

1. 安装工具包 (安装到标准位置加入path, 不能用于依赖)

```sh
npm install -g <package-name>
```

2. 安装依赖包 (安装到当前目录的`node_modules`子目录, 用于项目依赖 不能用于命令行调用)

```sh
npm install <package-name>
```

3. 将工具包链接到本地以依赖之

```sh
npm link express
```

现在本地的项目就可以`require('express)`了

### Using n

```sh
n # 输出已安装的Node.js版本
n latest # 安装或启用最新的Node.js版本
n <version> # 安装或使用指定版本
n use <version> [args ...] # 使用参数执行指定版本的Node.js
n rm <version ...> # 删除Node.js版本
n --latest # 输出目前Node.js的最新可用版本
n ls # 列出Node.js的所有可用版本
n -v # 输出n的版本
n -h # 帮助...
```

## node命令行

```sh
node script.js # 运行js文件
node -e "<expr>" # 运行特定语句
node # 进入REPL模式
```

## My way on learning node.js

### Creating a simple HTTP server

```js
//app.js

var http = require('http');

http.createServer(function(req,res) {
	res.writeHead(200, {'Content-Type':'text/html'});
	res.write('<h1>Node.js</h1>');
	res.end('<p>Hello World</p>');
}).listen(3000);

console.log('HTTP server is listening at port 3000');
```

- `require(lib)` 使用外部模块: 加载外部js, 并返回整个模块的引用. 本地文件需要加相对地址前缀`./`(如本地User模块: `./User`)

### 异步I/O 与事件式编程

既不是阻塞式I/O, 也不是多线程处理I/O

Node.js 是单线程且事件驱动的

#### 回调函数 / 异步读取文件

```js
var fs = require('fs');

fs.readFile('app.js', 'utf-8', function(err,data) {
	if (err) {
		console.error(err);
	} else {
		console.log(data);
	}
});
```

PS: 同步读文件: `var data = fs.readFile(filename, encoding)`

### 模块

文件即模块. 主要关注接口的设计.

#### 创建模块

在`Hello.js`中写入以下内容:

```js
var name;

exports.setName = function(newName) {
	name = newName;
}

exports.sayHello = function() {
	console.log('Hello ' + name);
}
```

- `exports.interface_name = something` 用于定义接口

> 其实模块加载出去后返回`module.exports`的引用.

#### 使用模块

```js
var mod = require('./Hello');
mod.setName('Hybrid');
mod.sayHello();

// module is singleton
var mod2 = require('./Hello');
mod2.setName('Texus');
mod.sayHello(); // Hello Texus
```

- 单次加载: 多次`require`同一个模块得到的是同一个对象

#### 覆盖`exports`

In module file (such as Hello.js):

```js
module.exports = function() {
	var name;
	
	this.setName = function(newName) {
		name = newName;
	};
	
	this.sayHello = function(newName) {
		console.log('Hello ' + name);
	};
};
```

可以直接返回类定义, 可以如下使用:

```js
var Hello = require('./Hello');

var hello = new Hello();
hello.setName('Juliet');
hello.sayHello();

var greet = new Hello();
greet.setName('Romeo');
greet.sayHello();
```

### 包

包是一个文件夹;

入口:

- 通过`package.json`的`Main`域来定义, 如果没有定义, 寻找以下文件
- `pkg_dir/index.js`
- `pkg_dir/index.node`

package.json 文件标准(以下代码非JSON):

```
{
	name: String // digits + lower letters + underline, no whitespace
	description: String
	version: String // as Semantic Versioning
	keywords: [String]
	maintainers:[{name:String,email?:String,web?:String}]
	contributors:[{name:String,email?:String,web?:String}]
	bugs: String // address to report bugs
	licenses: [{type:String,url:String}]
	repositories: [{type:String, url:String, path?:String}]
}
```

### 调试

1. 命令行调试

```sh
node debug script.js # enter debug terminal program

run, restart, kill
sb() # set breakpoint at this line
sb(line_number) # set breakpoint at specific line
sb('func_name') # set breakpoint at the entry of a function
bt # show backtrace
list(5) # list 5 lines before and after current exec line
watch('expr') # add expr to watch list
watchers # show expr and value for all watched exprs
repl # open context-eval environment

```

2. 配合node-inspector远程调试

步骤:

1. 在一个终端运行`node-inspector`
2. 在另一个终端运行`node --debug-brk debug.js`
3. 在Chrome中打开`localhost:8080/debug?port=5858`