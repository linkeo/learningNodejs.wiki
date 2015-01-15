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

### 全局对象

node.js的全局对象是`global`, 所有全局变量都是`global`对象的属性.

定义全局变量 <=> 定义全局对象的属性

#### process

`process`描述node.js的进程状态, 提供与操作系统的简单接口. 命令行程序必备.

- `process.argv`, 第一个元素为`node`, 第二个元素为脚本文件名, 第三个元素开始为运行参数.

- `process.stdout` 是标准输出流, `process.stdout.write()` 是比`console.log()` 更加底层的接口.
Ω
- `process.stdout` 是标准输入流, 初始时是暂停的, 要想使用要先恢复流:

```js
process.stdin.resume();                        
process.stdin.on('data', function(data) {
	process.stdout.write('read from console: ' + data.toString());
});
```

- `process.nextTick(callback)`, 为下一次事件循环设置任务.

> `setTimeout(fn,0)` 效率比 `process.nextTick(callback)` 低得多.

#### console

`console`用于提供控制台标准输出.

- `console.log()`: 输出字符串并换行. 若有多个参数则以类似`printf()`的形式进行格式输出.

- `console.error()`: 用法与`console.log()`相同, 只是输出到标准错误流.

- `console.trace()`: 向标准错误流输出当前调用栈.

### 常用工具库 `util`

`util`提供常用函数的集合, 用于弥补核心JavaScript的功能不足.

#### util.inherits

`util.inherits(constructor, superConstructor)`实现了对象间的原型继承.

JavaScript没有提供语言级别的对象继承, 而是通过原型复制来实现的.

函数用法:

```js
var util = require('util');

function Base() {
	this.name = 'base';
	this.base = 1991;
	
	this.sayHello = function() {
		console.log('Hello ' + this.name);
	}
}

Base.prototype.showName = function() {
	console.log(this.name);
}

function Sub() {
	this.name = 'sub';
}

util.inherits(Sub, Base);

var objBase = new Base();
objBase.showName();
objBase.showHello();
console.log(objBase);

var objSub = new Sub();
objSub.showName();
//objSub.sayHello();
console.log(objSub);
```

- `util.inherits` 仅仅让子类复制父类原型`prototype`中定义的属性和函数. 构造函数内部创造的属性和方法不会被继承.

#### util.inspect

`util.inspect(object, [showHidden], [depth], [color])`是将任意对象转换成字符串的方法;

参数:

- `object`: 要转换的对象
- `showHidden`: 是否显示更多隐藏信息
- `depth`: 控制最大递归层数, 默认为2
- `color`: 是否显示彩色效果

> 并不是`toString`, `description`之类的字符串化函数.

### 事件驱动 `events`

#### events.EventEmitter | 事件发射器

`events`模块只提供一个对象: `events.EventEmitter`. `EventEmitter`是事件发射与事件监听器的封装.

用法:

- `EventEmitter.on(event, listener)` 为指定事件注册一个监听器, 接受字符串`event`和回调函数`listener`
- `EventEmitter.emit(event, [arg1], [arg2], [...])` 发射`event`事件
- `EventEmitter.once(event, listener)` 为指定事件注册一个一次性监听器
- `EventEmitter.removeListener(event, listener)` 移除指定事件的某个监听器, `listener`必须是已注册的监听器.
- `EventEmitter.removeAllListeners([event])` 移除所有监听器或移除某事件的所有监听器.

#### error 事件

`EventEmitter`定义了一个特殊的事件`error`, 通常在遇到异常时发射`error`事件, 如果没有`error`的监听器, node.js则会当做异常处理, 退出程序并输出调用栈. 所以一般要为会发射`error`事件的对象设置监听器.

#### 继承`EventEmitter`

大多数时候不会直接使用`EventEmitter`, 而是在对象中继承它. 首先因为事件监听和发射应该是对象的方法, 其次因为JavaScript的原型机制支持多重继承.

### 文件系统 `fs`

`fs`模块是文件操作的封装, 提供文件的读, 写, 更名, 删除, 遍历目录, 链接等POSIX文件系统操作. 且所有操作都提供了异步和同步的两个版本.

#### fs.readFile

`fs.readFile(filename, [encoding], [callback(err,data)])` 是最简单的读取文件的函数. 

参数:
- `encoding`: 文件的字符编码, 不指定则以`Buffer`的形式表示二进制数据.

> 同步版本: `fs.readFileSync(filename, [encoding]) -> data`

#### fs.open

`fs.open(path, flags, [mode], [callback(err,fd)])`是POSIX`open`函数的封装, 与C标准库的fopen类似.

参数:

- `path`: 文件的路径
- `flag`: 可以是`r`,`r+`,`w`,`w+`,`a`,`a+`. 分别表示读取(r), 写入(w), 追加(a), 以及其读写版本. 其中除了`r`,`r+`以外都会在文件不存在时创建
- `mode`: 创建文件时指定的权限, 默认`0666`(所有用户只有读写权限, 没有执行权限)

回调函数传递参数`fd`为文件描述符.

#### fs.read

`fs.read(fd,buffer,offset,length,position,[callback(err,bytesRead,buffer)])`是POSIX`read`函数的封装, 提供比`fs.readFile`更底层的接口.

### HTTP服务器与客户端

`http`模块封装了一个高效的HTTP服务器和一个简单的HTTP客户端. `http.Server` 是一个基于事件的HTTP服务器, 部分由下层C++实现, 接口由JavaScript封装, 兼顾高效与简易. `http.request` 则是一个HTTP客户端工具, 用于向HTTP服务器发起请求.

#### HTTP服务器

`http.Server` 提供一套封装级别很低的API, 仅仅是流控制与简单的消息解析.

##### 服务器事件

`http.Server`是基于事件的HTTP服务器, 所有请求都被封装为独立的事件. 它继承自`EventEmitter`, 提供以下事件:

- `request`: 当客户端请求到来时触发, 提供两个参数`req`和`res`, 分别为`http.IncomingMessage`和`http.ServerResponse`的实例, 表示请求和响应信息.

- `connection`: 当TCP连接建立时触发, 提供一个参数`socket`, 为`net.Socket`的实例. `connection`事件的粒度大于`request`, 因为客户端在Keep-Alive模式下可能会在同一个连接内发送多次请求.

- `close`: 当服务器关闭时触发, 注意: 不是在用户断开连接时.

- `checkContinue`, `upgrade`, `clientError` 事件通常不需要关注, 这里不介绍.

`request`是最常用的事件, 所以node.js提供了一个捷径: `http.createServer([requestListener])`, 功能为创建一个带有`request`事件监听的HTTP服务器.

##### 服务器请求

`http.IncomingMessage`是HTTP的请求信息. 由于请求体可能较长, 故提供以下三个事件用于控制请求体传输:

- `data`: 当请求体数据到来时触发, 提供一个参数`chunk`. 如果该事件没有被监听, 则请求体将被抛弃.

- `end`: 当请求体数据传输完成时被触发.

- `close`: 当用户结束请求时触发. 可能会在用户强制终止时触发.

`http.ServerRequest`属性:

- `complete`: 请求是否发送完成
- `httpVersion`: HTTP协议版本
- `method`: HTTP请求方法
- `url`: 原始请求路径
- `headers`: HTTP请求头
- `trailers`: HTTP请求尾(不常见)
- `connection`: 当前HTTP链接的socket
- `socket`: `connection`属性的别名
- `statusCode`: HTTP状态

##### 获取GET请求参数

使用`url`模块的`parse`函数解析请求url中的参数:

```js
var http = require('http');
var url = require('url');
var util = require('util');

http.createServer(function(req,res) {
	res.writeHead(200, {'Content-Type':'text/plain'});
	res.end(util.inspect(url.parse(req.url, true)));
}).listen(3000);
```

##### 获取POST请求内容

```js
var http = require('http');
var querystring = require('querystring');
var util = require('util');

http.createServer(function(req, res){
	var post = '';
	req.on('data', function(chunk) {
		post += chunk;
	});
	req.on('end', function() {
		post = querystring.parse(post);
		res.end(util.inspect(post));
	});
});
```

> 这种方法存在严重的效率和安全问题, 不要在生产应用中使用.

##### 服务器响应

函数:

- `response.writeHead(statusCode, [headers])`: 向请求的客户端发送响应头.

- `response.write(data, [encoding])`: 向请求的客户端发送响应内容. data是`Buffer`或字符串. 字符串则要指定`encoding`来说明编码(默认`utf-8`).

- `response.end([data], [encoding])`: 结束响应. 必须调用.

#### HTTP客户端

`http`模块提供两个函数用于向HTTP服务器发起请求: `http.request`与`http.get`.

##### 发送HTTP请求

`http.request(options, callback)`用于发起HTTP请求. `options`表示请求的参数, `callback`是请求的回调函数.

options:

- `host`: 请求网站的域名或IP地址
- `port`: 请求网战的端口, 默认80
- `method`: 请求方法, 默认GET
- `path`: 请求的相对路径, 默认为`/`. GET参数应包含其中.
- `headers`: 请求头内容

`callback`传递一个参数, 为`http.IncomingMessage`的实例.

###### 发送POST请求

```js
var http = require('http');
var querystring = require('querystring');

var contents = querystring.stringify({
	name: 'linkeo',
	email: 'linkeo@sohu.com',
	address: 'Nanjing University Gulou Campus'
});

var options = {
	host: 'www.linkeo.me',
	path: '/application/node/post.php',
	method: 'POST',
	headers: {
		'Content-Type': 'application/x-www-form-urlencoded',
		'Content-Length': contents.length
	}
};

var req = http.request(options, function(res) {
	res.setEncoding('utf-8');
	res.on('data', function(data) {
		console.log(data);
	});
});

req.write(contents);
req.end();
```

##### 发送GET请求

`http.get(options, callback)` 为`http.request`的简化版, 自动设置方法为GET, 且不需要手动调用`end()`.

```js
var http = require('http');

http.get({host: 'www.linkeo.me'}, function(res) {
	res.setEncoding('utf-8');
	res.on('data', function(data){
		console.log(data);
	});
});
```

##### 显式绑定`response`事件

同上GET的例子:

```js
var http = require('http');

var req = http.get({host: 'www.linkeo.me'});

req.on('response', function(res) {
	res.setEncoding('utf-8');
	res.on('data', function(data){
		console.log(data);
	});
});
```
