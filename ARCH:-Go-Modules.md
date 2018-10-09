## Go Modules
`Modules`是Go官方提供的最新的包管理的方式, 它被作为一个实验性质的可选择加入的特性, 放入到Go1.11中. 并且承诺, 在未来的发行版本中, 即使相关的使用细节会发生变化, 由当前Go1.11`Moduels`工具或者`vgo`定义的`Module`依然是被支持的.

## Reference
这里列出一些帅帅的参考文档, 感兴趣的可以去读一读
* `go help mod`
* [Official Wiki](https://github.com/golang/go/wiki/Modules)
* https://tonybai.com/2018/07/15/hello-go-module/
* https://groups.google.com/forum/#!msg/golang-dev/a5PqQuBljF4/61QK4JdtBgAJ
* https://research.swtch.com/vgo

## Preface
Go的包管理方式经历过一些变化, `Modules`也被官方设计成尽量兼容过去. 暂且, 我们先不管它, 只关注如何单纯使用`Modules`. 另外, 一些概念的解释, 为了简单易懂, 将不会用严谨的术语来描述. 有兴趣的同学, 可自行阅读[官方wiki](https://github.com/golang/go/wiki/Modules) 

由于文档面向的是各位.net同学, 所以默认的操作系统是windows10 64位(即`$GOOS=windows $GOARCH=amd64`). 

肯定的, 我们需要安装[go1.11](https://golang.org/doc/install?download=go1.11.1.windows-amd64.msi), 这个需要翻墙, 如果不能请联系我. 这个文件是installer文件, next, next, next就可以了. 安装完成后, 已经设置环境变量`%GOROOT%`, 并将`%GOROOT%\bin`添加到`%PATH%`, 
我们需要设置`%GOPATH%`, 并将`%GOPATH%\bin`添加到`%PATH%`.(的确可以不用设置, go1.11会默认给一个, 但是`Modules`并没用完全普及, 一些老的工具, 如下文vscode中的一些工具, 依然需要老的包管理机制)
  
而关于IDE, 写Go使用的IDE并没有什么限制, 只是注意提交代码时, 正确修改.gitignore文件, 忽略到IDE生成的文件. 考虑到大部分.net同学对`Visual Studio Code`呼声很高, 我也在此次项目中尝试使用, 下文中提到的Demo代码会被放入到该库下的hello_modules子目录下(比如`$sample`, 就是`../hello_modules/sample`).  

### 关于使用`vscode` 
vscode`Terminal`使用的是`powershell`, 所以本文所有的命令行需要在`powershell`下运行

* 需要安装`extension: Go`, 然后右下角会提示装一些工具, 但可能会出现类似的错误:
```
Installing 12 tools at D:\workspace\go\bin
  gocode
  gopkgs
  go-outline
  go-symbols
  guru
  gorename
  dlv
  gocode-gomod
  godef
  godef-gomod
  goreturns
  golint

...

go-outline:
Error: Command failed: C:\Go\bin\go.exe get -u -v github.com/ramya-rao-a/go-outline
github.com/ramya-rao-a/go-outline (download)
Fetching https://golang.org/x/tools/go/buildutil?go-get=1
https fetch failed: Get https://golang.org/x/tools/go/buildutil?go-get=1: proxyconnect tcp: net/http: TLS handshake timeout
package golang.org/x/tools/go/buildutil: unrecognized import path "golang.org/x/tools/go/buildutil" (https fetch: Get https://golang.org/x/tools/go/buildutil?go-get=1: proxyconnect tcp: net/http: TLS handshake timeout)
github.com/ramya-rao-a/go-outline (download)
Fetching https://golang.org/x/tools/go/buildutil?go-get=1
https fetch failed: Get https://golang.org/x/tools/go/buildutil?go-get=1: proxyconnect tcp: net/http: TLS handshake timeout
package golang.org/x/tools/go/buildutil: unrecognized import path "golang.org/x/tools/go/buildutil" (https fetch: Get https://golang.org/x/tools/go/buildutil?go-get=1: proxyconnect tcp: net/http: TLS handshake timeout)
``` 
这些错误是由于编译这些工具需要的[Go子包](https://github.com/golang/go/wiki/SubRepositories)需要翻墙才能访问; 这里可以使用一个暂时的方法:
```
$ git clone https://github.com/qing6/play-cmds.git $env:GOPATH/src/play-cmds
$ cd $env:GOPATH/src/play-cmds/go-get
$ go build .
$ ./go-get.exe
```
该程序其实就是讲github上的mirror库clone到本地, 如果出现这样的错误:
```
>>> 04:11:08 Merge pkg: golang.org/x/net
Cloning into 'D:/workspace/go/src/golang.org/x/net'...
remote: Enumerating objects: 30, done.
remote: Counting objects: 100% (30/30), done.
remote: Compressing objects: 100% (22/22), done.
fatal: early EOFs:  30% (2377/7922), 452.01 KiB | 895.00 KiB/s
fatal: The remote end hung up unexpectedly
fatal: index-pack failed
error: RPC failed; curl 56 SSL read: error:1408F119:SSL routines:SSL3_GET_RECORD:decryption failed or bad record mac, errno 0
```
目测可能是github那边踢我了, 重新执行就好
```
$ ./go-get.exe
```
如果是别的错误, 请联系我. 当程序正常退出后, 就可以重新编译vscode需要的工具啦.(找不到? 重启vscode, 会有提示)
```
Installing 1 tool at D:\workspace\go\bin
  gorename

Installing golang.org/x/tools/cmd/gorename SUCCEEDED

All tools successfully installed. You're ready to Go :).
```
看到这样的输出, 应该是全部编译成功了.
* 请将vscode设置为自动保存, 具体参考[传送门](https://blog.csdn.net/westlonly/article/details/78048049)   

## Usage
`Modules`这个工具, 顾名思义, 就是管理`Module`. 何为`Module`, 你可以认为就是一个第三方(如github)上的repo. 这个repo, 可以对应为一个`go package`, 比如像`$sample`. 也可以包含多个`go package`, 比如像`$sample1`.

既然有代码, 那么就会有依赖. `Module`会记录精准的所需依赖的信息, 以此来达到可重现的构建. 一个`Module`会依赖很多其他的`Module`, 那如何做到"精准"? 很简单, `Module`是版本化的. 这里有个[Semantic Versioning](https://semver.org/)的概念, 简单来说, 当我们使用git发布一个版本的时候, 必须要使用`git tag`命令来打标签, 并提交到git远程库上. 而标签的格式, 需要遵循`v(major).(minor).(patch)`, 比如`v0.1.0, v1.2.3, or v3.0.1`.
* Major: 数字改变, 表示上升一个大版本, 该版本的特性是不兼容老版本的. 比如, 少了几个方法, 修改了一些结构体的定义.  
* Minor: 数字改变, 表示上升的版本较上一个版本, 多了一些新的特性. 比如, 某一个结构体的多了一些方法.  
* Patch: 数字改变, 表示上升的版本, 仅仅是修复了上一个版本的一些BUG.  

`Module`记录的信息, 放在何处? 当前项目根目录下的`go.mod`文件. 所以一个`Module`的目录结构看起来应该是这样的.
```
project/
├── go.mod
├── bar
│   └── bar.go
└── foo
    └── foo.go
```

`go.mod`文件看起来是这样的
```
module example.com/me/hello

require (
  github.com/some/dependency v1.2.3
  github.com/another/dependency/v4 v4.0.0
)

replace example.com/me/goodbye => ../goodbye
```
`go.mod`中定义了4个指令: `module`, `require`, `exclude`, `replace`
* module: 定义了**module path**, 当`Module`是单独的包(如`$sample`)时, **module path**就是包的导入路径. 当`Module`是多个包的集合(如`$sample1`)时, **module path**是包的导入路径的公共前缀.
* require: 一般指定了一组依赖的其他`module`, 并显式地标明它的语义版本.(?)
* replace:
* exclude:

注意, 之前提到过, 由于go之前有别的包管理方式, 所以定义的`module`, 须要在`%GOPATH%\src`目录树外. 比如,
```
# 看一下我的GOPATH
$ go env GOPATH

D:\workspace\go

# 看一下我的`$sample`module的项目路径
$ pwd


Path
----
D:\workspace\goplay\ezr-wiki\hello_modules\sample
```
  
### 如何定义一个`Module`, 即如何写一个帅帅的新项目
代码例子: `$sample`

在非`%GOPATH%\src`目录树下, 创建一个sample目录, 并定义module path
```
$ mkdir D:\workspace\goplay\ezr-wiki\hello_modules\sample
$ cd D:\workspace\goplay\ezr-wiki\hello_modules\sample

# 定义module path, 其实, 就是创建 go.mod文件, 并在文件追加一行: 'module github.com/qing/sample'
$ go mod init github.com/qing/sample
```

进入到目录, 刷刷刷写代码. 这时, 我发现需要使用`github.com/pkg/errors`这个包. 可以输入:
```
# # 这里表示获取 github.com/pkg/errors 库中最大的语义版本, 写这段的时候, https://github.com/pkg/errors最大的tag, 是v0.8.0
$ go get github.com/pkg/errors

go: finding github.com/pkg/errors v0.8.0
go: downloading github.com/pkg/errors v0.8.0
```
我们可以发现: 
* go.mod文件被修改了, 多了'require github.com/pkg/errors v0.8.0'一行
```
$ cat go.mod
```
* 多了一个go.sum文件, 这个文件的作用可以暂时不用管
* 像nuget那样, 每个包的每个版本的代码会被存放在一个目录. 其实被放到了这里:%GOPATH%/pkg/mod. 可以这样查看
```
$ tree $env:GOPATH/pkg/mod
```

然后就可以在代码中引入这个包.
```
package sample

import (
	"encoding/json"
	"os"

	"github.com/pkg/errors"
)
```

假设我又需要一个包, 但这个包直接获取需要翻墙, 比如`golang.org/x/text/font`. (由于之前运行的程序是我将golang.org/x下子包都拉下来了, 在%GOROOT%/src, vscode能直接找到, 但是`go build`是执行不了的)
```
$ go get golang.org/x/image/font

go get golang.org/x/image/font: unrecognized import path "golang.org/x/image/font" (https fetch: Get https://golang.org/x/image/font?go-get=1: dial tcp 216.239.37.1:443: connectex: A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond.)

$ go build 
sample.go:9:2: unknown import path "golang.org/x/image/font": cannot find module providing package golang.org/x/image/font
```
直接获取, 会出现类似这样的错误. 基本上原因就是, 需要翻墙... 可以这样解决
```
$ go mod edit "-replace=golang.org/x/image=github.com/golang/image@master"
$ go get github.com/golang/image

go: finding github.com/golang/image latest
go: downloading github.com/golang/image v0.0.0-20180926015637-991ec62608f3
``` 

### 发布一个`Module`
代码例子: `$sample2`

初始化项目
```
$ go mod init github.com/qing/sample2
```
写代码, 写一个功能函数
```
func Hello(name string) string {
	return fmt.Sprintf("Hello, %s", name)
}
```
这时, 如果我想要发布, 需要使用go命令的相关操作
```
$ go mod tidy
$ go fmt .
$ go build .
# 可以执行 `$ go test all`, 所有依赖的单元测试也会执行
$ go test .
```
进行git操作, 最重要的, 按照语义版本打tag并提交
```
$ git init
$ git add .
$ git commit "-m 'First commit'"
$ git tag -a v1.0.0 -m "Version: 1.0"
```

过了一段时间我增加了一个新的功能
```
func Hi(name string) string {
	return fmt.Sprintf("Hi, %s", name)
}
```
操作与之上类似, 最终要的依然是如何打tag: 这次算增加了一个特性, 所以
```
$ git tag -a v1.1.0 -m "Version: 1.1, add Hi"
```

又过了一段时间我增加了一个新的功能
```
func HowAreYou(name string) string {
       panic("mock something fail: this is BUG")
}
```
操作与之上类似, 这次依然只是增加了一个特性, 所以
```
$ git tag -a v1.1.0 -m "Version: 1.2, add HowAreYou"
```

修复上面模拟的错误
```
func HowAreYou(name string) string {
       if len(name) <= 2 {
              return Hi(name)
       }
       return Hello(name)
}
```
操作与之上类似, 这次是修复了一个BUG, 所以
```
$ git tag -a v1.1.0 -m "Version: 1.2.1, Fix Bug of HowAreYou"
```

当我想要大改项目, 不再提供`func Hello`, `func Hi`, `func HowAreYou`, 转而提供统一的 `func Greeting`, 意味着, 当前`Module`的版本不能向前兼容, 语义版本应该为`v2.0.0`. 具体有2中操作方式:
* 创建新的分支:
```
$ git checkout -b v2
... # 完成代码
$ go mod edit --module=github.com/qing/sample2/v2
... # go命令操作
... # git 操作
$ git tag -a v2.0.0 -m "Version: 2.0.0, incorprate functions into one Greeting"
```
修改代码
* 创建子目录
```
$ mkdir ./v2
$ cd v2
$ git mod init github.com/qing/sample2/v2
... # 修改代码
... # go命令操作
... # git 操作
$ git tag -a v2.0.0 -m "Version: 2.0.0, incorprate functions into one Greeting"
```

### 依赖一个`Module`
* 升级小版本
  * go get -u to use the latest minor or patch releases
  * go get -u=patch to use the latest patch releases
  * go get github.com/gorilla/mux@v1.6.2
  * go get github.com/gorilla/mux@e3702bed2
  * go get github.com/gorilla/mux@'<v1.6.2'.
* 升级大版本
  * go get github.com/gorilla/mux/v2; import github.com/gorilla/mux/v2








