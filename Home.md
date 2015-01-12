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

1. 安装工具包 (加入path, 不能用于依赖)

```sh
npm install -g <package-name>
```

2. 安装依赖包 (不能用于命令行调用)

```sh
npm install <package-name>
```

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
var http = require('http');

http.create
```