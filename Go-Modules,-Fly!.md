# 序
`go version go1.11 windows/amd64`  
terminal: `powershell`

# 快速开始
## 构建一个包
进入一个**非**环境变量GOPATH下的目录. 查看GOPATH:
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
同样, 找一个非GOPATH下的目录, 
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
$ go get github.com/ezrLab/testmoda
$ go build .
$ ./b.exe
```

## 各种示例
#### 使用
* 如何在go1.11下启用go module，在GOPATH下和非GOPATH下有什么区别或者问题
...

#### 更新依赖
* 如何同步当前依赖关系 go build/run/get
* 如何移除不需要的依赖项 go mod tidy
* 如何修改依赖版本, v(major).(minor).(patch)这个又是什么，如何判断我的项目更新需要升什么版本, 以及我自己的项目如何标记版本号
* 如何将我需要的一个包升级到master
...

#### 解决包获取问题
* 如何解决需要翻墙包的问题, go mod replace
* 如何使用goproxy, 它的作用又是什么? 可以贴上我之前写的gitlab上使用go get 的链接
...

#### vendor机制
* 如何使用vendor模式(go mod vendor)，vendor又是什么, 有什么作用
* 如何使用vendor进行编译go build -mod=vendor
...

#### 编译
* 如何检查依赖变动并编译，任何依赖变动将导致编译失败 go build -mod=readonly
...

#### 有哪些坑需要注意
* 模块名和当前项目路径不一致时，包找不到的问题(永涛之前碰到的问题)
...

## 参考资料链接
* [安装go官方文档](https://https://golang.org/doc/)

