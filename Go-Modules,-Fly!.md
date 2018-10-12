# 序
`go version go1.11 windows/amd64`  
terminal: `powershell`

# 快速开始
## 构建一个包
进入一个**非**环境变量`GOPATH`下的目录. 查看`GOPATH`:
```
$ go env GOPATH 
```
创建一个目录a, 在该目录下创建个文件a.go.
```
$ mkdir a
$ new-item a/a.go
```
编辑代码
```go
package a

import (
	"fmt"

	"github.com/pkg/errors"
)

func Feed(args ...string) error {
	if len(args) == 0 {
		return errors.New("so hungry~")
	}
	for _, food := range args {
		fmt.Println("eat ", food, " ...")
	}
	fmt.Println("Ge~~~")
	return nil
}
```
假设我们想提供一个包, 包路径`github.com/ezrLab/testmoda`, 进入到a目录下
```
$ go mod init github.com/ezrLab/testmoda
$ go get all
$ go build .
$ git init
$ git add .
$ git commit -m "First commit"
$ git tag -a v1.0.0 -m "First version" 
$ git remote add origin git@github.com:ezrLab/testmoda.git
$ git push -u origin master --tags
```
此时, 我们完成了包`github.com/ezrLab/testmoda`的构建.  
## 引用一个包
同样, 找一个非环境变量`GOPATH`下的目录, 
```
$ mkdir b
$ mkdir b/b.go
```
编辑代码
```go
package main 

import "github.com/ezrLab/testmoda"

func main() {
	a.Feed("牛肉", "排骨", "橙子")
}
```
我们需要使用我们刚才构建的包
```
$ cd b
$ go mod init github.com/ezrLab/testmodb
$ go get github.com/ezrLab/testmoda
$ go build .
$ ./b.exe
```

# 各种场景
## 使用
* 在go1.11下如何使用Modules?  
默认情况下, 在一个非环境变量`GOPATH`下创建工程目录初始化一个module. 而默认情况, 指得是环境变量`GO111MODULE`未被设置, 或者显示设置为`auto`.  
也可以显示设置环境变量`GO111MODULE=on`, 这样可以在任意目录下使用Modules

## 更新依赖
* 如何同步当前依赖关系 
`go build``go run``go get` 等一列go命令在


* 如何移除不需要的依赖项 
```
$ go mod tidy
```
* 如何修改依赖版本
`go get module@newSmver` 比如: 将github.com/ezrLab/testmodas升级到v1.1.0
```
$ go list -m github.com/ezrLab/testmoda
github.com/ezrLab/testmoda v1.0.0
$ go get github.com/ezrLab/testmoda@v1.1.0
$ go list -m github.com/ezrLab/testmoda
github.com/ezrLab/testmoda v1.1.0
```

* (major).(minor).(patch)这个是什么, 如何使用
语义版本  
major: 当对module的更改出现了无法向前兼容的情况下, 数字发生改变. 比如: 修改`github.com/ezrLab/testmoda`中的Feed函数:
```go
func Feed(args ...struct{name string; num int}) error {
  // do something ...
}
```
这种属于不能向前兼容, 需要升级个大版本.  

minor: 当对module的更改仅仅是增加了一些特性, 数字发生变化. 比如:`github.com/ezrLab/testmoda`中加入`func mockAddFeature2()`
项目还是能向前兼容的, 升级个小版本

patch: 当对module的更改是修复bug, 数字发生变化.

* 如何判断我的项目更新需要升什么版本, 以及我自己的项目如何标记版本号
了解到[semver]是什么后, 查找依赖, 或者自己发布版本打tag, 都需要遵循这个标准.

在当前module中跟新最新的依赖:  
`go get -u`使用最新的minor或者patch版本  
`go get -u=patch`使用最新的patch版本  

假设一个module a, 它的所有版本如下,
```
$ git tag
v1.2.1
v1.2.0
v1.1.3
v1.1.2
v1.1.1
v1.1.0
v1.0.0
```
而引用module a的module b, 目前使用的版本是`v1.1.2`, 那么`go get -u a`将使用`v1.2.1`版本, `go get -u=patch a`将使用`v1.1.3`

* 如何将我需要的一个包升级到master
```
$ go get github.com/gorilla/mux@master
```

## 解决包获取问题
* 如何解决需要翻墙包的问题
有一些包像`golang.org/x/...`, `cloud.google.com/...`访问需要翻墙, 按理说, `replace`可以解决这个问题, 然而多次尝试是, 发现并不能.
所以只能寄希望于goproxy. goproxy服务器需要翻墙.

* 如何使用goproxy, 它的作用又是什么? 
环境变量`GOPROXY, 设置

## vendor机制
* 什么是vendor模式  
原先go管理依赖包提供的特性, 将所有依赖包源码按照导入路径存放入项目的vendor目录中, 编译时, 优先从vendor中找到依赖包进行编译.

* 如何使用vendor模式
使用`go mod vendor`该命令, 会将依赖包都拷入到项目的vendor目录下

* 如何使用vendor进行编译
调用时携带`-mod=vendor`构建flag, go命令假定vendor目录下保存的正确的依赖包, 从而忽略go.mod中的依赖包描述. 所以要正确执行, vendor中
必须要有全部的依赖包
```
$ go mod vendor
$ go build -mod=vendor
```

## 编译
* 如何检查依赖变动并编译，任何依赖变动将导致编译失败.
调用时携带`-mod=readonly`构建flag, 比如:
```
$ go build -mod=readonly
build github.com/ezrLab/testmodb: cannot find module for path github.com/ezrLab/testmoda
$ go list -mod=readonly
go: updates to go.mod needed, disabled by -mod=readonly
```   
`-mod`构建flag能够对更新和使用go.mod提供额外的控制, 如果调用时携带`-mod=readonly`, go命令将不允许隐式自动更新go.mod文件. 然而依然会检测, 这样, 任何一个对go.mod至关重要的改变都会导致go命令执行出错. 我们就能确定go.mod是否需要升级.  
`go get`命令不受此影响, 携带`-mod=readonly`依然保留了更新go.mod文件的权限  
`go mod`命令没有这个构建flag

## 有哪些坑需要注意
* 模块名和当前项目路径不一致时，包找不到的问题(永涛之前碰到的问题)
//TODO

## 参考资料链接
* [安装go官方文档](https://https://golang.org/doc/)

