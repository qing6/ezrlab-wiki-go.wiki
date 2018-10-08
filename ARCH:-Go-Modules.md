## Go Modules
`Modules`是Go官方提供的最新的包管理的方式, 它被作为一个实验性质的可选择加入的特性, 放入到Go1.11中. 并且承诺, 在未来的发行版本中, 即使相关的使用细节会发生变化, 由当前Go1.11`Moduels`工具或者`vgo`定义的`Module`依然是被支持的.

## Reference
这里列出一些帅帅的参考文档, 感兴趣的可以去读一读

## Preface
Go的包管理方式经历过一些变化, `Modules`也被官方设计成尽量兼容过去. 暂且, 我们先不管它, 只关注如何单纯使用`Modules`.

由于文档面向的是各位.net同学, 所以默认的操作系统是windows10 64位(即`$GOOS=windows $GOARCH=amd64`). 

肯定的, 我们需要安装[go1.11](https://golang.org/doc/install?download=go1.11.1.windows-amd64.msi), 这个需要翻墙, 如果不能请联系我. 这个文件是installer文件, next, next, next就可以了. 安装完成后, 已经设置环境变量`%GOROOT%`, 并将`%GOROOT%\bin`添加到`%PATH%`, 
我们需要设置`%GOPATH%`, 并将`%GOPATH%\bin`添加到`%PATH%`.(的确可以不用设置, go1.11会默认给一个, 但是`Modules`并没用完全普及, 一些老的工具, 如下文vscode中的一些工具, 依然需要老的包管理机制)
  
而关于IDE, 写Go使用的IDE并没有什么限制, 只是注意提交代码时, 正确修改.gitignore文件, 忽略到IDE生成的文件. 考虑到大部分.net同学对`Visual Studio Code`呼声很高, 我也在此次项目中尝试使用, 一些Demo代码会被放入到该库下的hello_modules子目录下.  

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

```
* 请将vscode设置为自动保存, 具体参考[传送门](https://blog.csdn.net/westlonly/article/details/78048049)   

## 






