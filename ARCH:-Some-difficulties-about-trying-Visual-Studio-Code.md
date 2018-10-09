## Extension: Go
`Go插件`会安装一些go代码分析工具, 这些工具以可执行文件的形式位于`%GOPATH%\bin`. 如果这些工具不能正确安装, 貌似用VsCode写go
就很不爽了. 以下罗列以下我遇到的错误:

#### Q1 科学上网是个大问题!
编译一些工具需要的包, 需要翻墙获取, 比如, <OUTPUT>出现这样的输出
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
这些错误是由于编译这些工具需要的[Go子包](https://github.com/golang/go/wiki/SubRepositories)需要翻墙才能获取.  

A: 这里可以使用一个暂时的方法, 用我写的一个小程序将这些子包从github.com上的镜像下载到本地GOPATH下:
```
$ git clone https://github.com/qing6/play-cmds.git $env:GOPATH/src/play-cmds
$ cd $env:GOPATH/src/play-cmds/go-get
$ go build .
$ ./go-get.exe
```

* 如果出现这样的错误:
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

* 如果是别的错误, 请联系我. 当程序正常退出后, 就可以重新编译vscode需要的工具啦. (找不到? 重启vscode, 会有提示)

* 当<OUTPUT>看到这样的输出, 应该是全部编译成功了.
```
Installing 1 tool at D:\workspace\go\bin
  gorename

Installing golang.org/x/tools/cmd/gorename SUCCEEDED

All tools successfully installed. You're ready to Go :).
```

#### Q2 Go包管理的技术债该还了!
编译一些工具需要的包, 代码发生了不能向前兼容的改变. (哎, `Modules`快快普及吧, 真受不了), 这是今天(2018-10-09)刚发现的. <OUTPUT>出现这样的输出:
```
Installing 2 tools at D:\workspace\go\bin
  gocode-gomod
  godef-gomod

Installing github.com/stamblerre/gocode FAILED
Installing github.com/ianthehat/godef FAILED

2 tools failed to install.

gocode-gomod:
Error: Command failed: C:\Go\bin\go.exe build -o D:\workspace\go\bin\gocode-gomod.exe github.com/stamblerre/gocode
# github.com/stamblerre/gocode/internal/suggest
D:\workspace\go\src\github.com\stamblerre\gocode\internal\suggest\suggest.go:138:3: cannot use func literal (type func(*token.FileSet, string) (*ast.File, error)) as type func(*token.FileSet, string, []byte) (*ast.File, error) in field value
# github.com/stamblerre/gocode/internal/suggest
D:\workspace\go\src\github.com\stamblerre\gocode\internal\suggest\suggest.go:138:3: cannot use func literal (type func(*token.FileSet, string) (*ast.File, error)) as type func(*token.FileSet, string, []byte) (*ast.File, error) in field value

godef-gomod:
Error: Command failed: C:\Go\bin\go.exe build -o D:\workspace\go\bin\godef-gomod.exe github.com/ianthehat/godef
# github.com/ianthehat/godef
D:\workspace\go\src\github.com\ianthehat\godef\godef.go:134:3: cannot use parser (type func(*token.FileSet, string) (*ast.File, error)) as type func(*token.FileSet, string, []byte) (*ast.File, error) in field value
# github.com/ianthehat/godef
D:\workspace\go\src\github.com\ianthehat\godef\godef.go:134:3: cannot use parser (type func(*token.FileSet, string) (*ast.File, error)) as type func(*token.FileSet, string, []byte) (*ast.File, error) in field value
```
这个问题是, 这两个工具均使用了go子包`golang.org/x/tool`, 而这个包的一个方法做了修改, 而我的那个小程序会永远将子包更新到最新的commit. (背锅? 我肯定是拒绝的!)  
[Issue](https://github.com/stamblerre/gocode/issues/4)
[哎呦嘿](https://github.com/golang/tools/commit/2f1727f1b37d7d257665debc72d4ae0b8e449748#diff-04792145c70ebd708928684da4875fe9R108)

A: [Extension: Go](https://github.com/Microsoft/vscode-go)的文件[.travis.yml](https://github.com/Microsoft/vscode-go/blob/c5280a35b3849485fe4083e160a9d7ceaf30d5c4/.travis.yml)标识出, 它需要2个包, [github.com/stamblerre/gocode](https://github.com/stamblerre/gocode), golang.org/x/tools. 问题出在这2个包代码版本不兼容. 正常是需要等待, **Extension: Go**, 或者**gocode**作者修改代码.

然而, 并不知道这些家伙什么时候改, 所以采用临时的解决方案:
* 只能先将本地tools包退回到合理的commit.
* 阻止`go get -u -v golang.org/x/tools`
```
$ cd $env:GOPATH/src/golang.org/x/tools
$ git reset --hard 8e930c179322b2

HEAD is now at 8e930c17 go/packages: change ParserError to ParseError
$ New-Item mock.txt
$ git add .
$ git commit "-m" "mock commit to prevent go get -u"
```
重启VsCode重新编译, <OUTPUT>出现这样的输出, 成功. 嘿嘿. (第一次认识到 git conflict 有好处的啊!)
```
Installing 2 tools at D:\workspace\go\bin
  gocode-gomod
  godef-gomod

Installing github.com/stamblerre/gocode SUCCEEDED
Installing github.com/ianthehat/godef SUCCEEDED

All tools successfully installed. You're ready to Go :).

```
成功后, 别忘了把`golang.org/x/tools`更新回去
```
$ cd $env:GOPATH/src/golang.org/x/tools
$ git reset --hard HEAD^

HEAD is now at 8e930c17 go/packages: change ParserError to ParseError
$ git pull

Updating 8e930c17..a2b3f7f2
Fast-forward
 cmd/godoc/Dockerfile.prod                          |   1 +
 cmd/godoc/Makefile                                 |  51 +++-
 cmd/godoc/README.godoc-app                         |  18 +-
 cmd/godoc/appinit.go                               |   1 +
 cmd/godoc/cloudbuild.yaml                          |  25 ++
 cmd/godoc/regtest_test.go                          |   5 +
 cmd/gorename/gorename_test.go                      |   2 +
 go/analysis/analysis.go                            |  42 +--
 go/analysis/analysistest/analysistest.go           | 121 +++++---
 go/analysis/analysistest/analysistest_test.go      |  22 +-
 go/analysis/cmd/analyze/analyze.go                 |   6 +-
 go/analysis/doc.go                                 | 316 +++++++++++++++++++++
 go/analysis/internal/checker/checker.go            |  25 +-
 go/analysis/passes/{vet => asmdecl}/asmdecl.go     |  70 ++---
 go/analysis/passes/asmdecl/asmdecl_test.go         |  13 +
 .../testdata/asm => asmdecl/testdata/src/a}/asm.go |   4 +-
 go/analysis/passes/asmdecl/testdata/src/a/asm1.s   | 314 ++++++++++++++++++++
 go/analysis/passes/asmdecl/testdata/src/a/asm2.s   | 256 +++++++++++++++++
 go/analysis/passes/asmdecl/testdata/src/a/asm3.s   | 191 +++++++++++++
 .../testdata/asm => asmdecl/testdata/src/a}/asm4.s |   1 -
 go/analysis/passes/asmdecl/testdata/src/a/asm5.s   | 192 +++++++++++++
 go/analysis/passes/asmdecl/testdata/src/a/asm6.s   | 192 +++++++++++++
 go/analysis/passes/asmdecl/testdata/src/a/asm7.s   | 192 +++++++++++++
 go/analysis/passes/asmdecl/testdata/src/a/asm8.s   | 164 +++++++++++
 go/analysis/passes/assign/assign.go                |  65 +++++
 go/analysis/passes/assign/assign_test.go           |  13 +
 .../assign.go => assign/testdata/src/a/a.go}       |   6 +-
 go/analysis/passes/buildtag/buildtag.go            | 158 +++++++++++
 go/analysis/passes/buildtag/buildtag_test.go       |  14 +
 .../passes/buildtag/testdata/src/a/buildtag.go     |  21 ++
 go/analysis/passes/ctrlflow/ctrlflow.go            | 225 +++++++++++++++
 go/analysis/passes/ctrlflow/ctrlflow_test.go       |  31 ++
 go/analysis/passes/ctrlflow/testdata/src/a/a.go    |  99 +++++++
 go/analysis/passes/findcall/findcall_test.go       |  18 +-
 go/analysis/passes/inspect/inspect.go              |  45 +++
 go/analysis/passes/internal/analysisutil/util.go   | 106 +++++++
 go/analysis/passes/loopclosure/loopclosure.go      | 126 ++++++++
 go/analysis/passes/loopclosure/loopclosure_test.go |  13 +
 .../testdata/src/a/a.go}                           |  28 +-
 .../passes/lostcancel/cmd/lostcancel/main.go       |  10 +
 .../passes/{vet => lostcancel}/lostcancel.go       | 178 +++++-------
 go/analysis/passes/lostcancel/lostcancel_test.go   |  13 +
 go/analysis/passes/lostcancel/testdata/src/a/a.go  | 173 +++++++++++
 go/analysis/passes/pkgfact/pkgfact.go              |  30 +-
 go/analysis/passes/pkgfact/pkgfact_test.go         |  18 +-
 go/analysis/passes/pkgfact/testdata/src/a/a.go     |   4 +-
 go/analysis/passes/pkgfact/testdata/src/b/b.go     |   2 +-
 go/analysis/passes/vet/assign.go                   |  54 ----
 go/analysis/passes/vet/buildtag.go                 | 128 ---------
 go/analysis/passes/vet/rangeloop.go                | 107 -------
 go/analysis/passes/vet/testdata/asm/asm1.s         | 315 --------------------
 go/analysis/passes/vet/testdata/asm/asm2.s         | 257 -----------------
 go/analysis/passes/vet/testdata/asm/asm3.s         | 192 -------------
 go/analysis/passes/vet/testdata/asm/asm5.s         | 193 -------------
 go/analysis/passes/vet/testdata/asm/asm6.s         | 193 -------------
 go/analysis/passes/vet/testdata/asm/asm7.s         | 193 -------------
 go/analysis/passes/vet/testdata/asm8.s             | 165 -----------
 .../passes/vet/testdata/buildtag/buildtag.go       |  18 --
 .../passes/vet/testdata/buildtag/buildtag_bad.go   |  15 -
 go/analysis/passes/vet/testdata/lostcancel.go      | 155 ----------
 go/analysis/validate.go                            |  10 +-
 go/packages/packages.go                            |  63 +++-
 go/packages/packages_test.go                       | 110 +++----
 go/packages/packagescgo_test.go                    |  60 ++++
 64 files changed, 3478 insertions(+), 2370 deletions(-)
 create mode 100644 cmd/godoc/cloudbuild.yaml
 create mode 100644 go/analysis/doc.go
 rename go/analysis/passes/{vet => asmdecl}/asmdecl.go (92%)
 create mode 100644 go/analysis/passes/asmdecl/asmdecl_test.go
 rename go/analysis/passes/{vet/testdata/asm => asmdecl/testdata/src/a}/asm.go (96%)
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm1.s
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm2.s
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm3.s
 rename go/analysis/passes/{vet/testdata/asm => asmdecl/testdata/src/a}/asm4.s (95%)
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm5.s
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm6.s
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm7.s
 create mode 100644 go/analysis/passes/asmdecl/testdata/src/a/asm8.s
 create mode 100644 go/analysis/passes/assign/assign.go
 create mode 100644 go/analysis/passes/assign/assign_test.go
 rename go/analysis/passes/{vet/testdata/assign.go => assign/testdata/src/a/a.go} (80%)
 create mode 100644 go/analysis/passes/buildtag/buildtag.go
 create mode 100644 go/analysis/passes/buildtag/buildtag_test.go
 create mode 100644 go/analysis/passes/buildtag/testdata/src/a/buildtag.go
 create mode 100644 go/analysis/passes/ctrlflow/ctrlflow.go
 create mode 100644 go/analysis/passes/ctrlflow/ctrlflow_test.go
 create mode 100644 go/analysis/passes/ctrlflow/testdata/src/a/a.go
 create mode 100644 go/analysis/passes/inspect/inspect.go
 create mode 100644 go/analysis/passes/internal/analysisutil/util.go
 create mode 100644 go/analysis/passes/loopclosure/loopclosure.go
 create mode 100644 go/analysis/passes/loopclosure/loopclosure_test.go
 rename go/analysis/passes/{vet/testdata/rangeloop.go => loopclosure/testdata/src/a/a.go} (58%)
 create mode 100644 go/analysis/passes/lostcancel/cmd/lostcancel/main.go
 rename go/analysis/passes/{vet => lostcancel}/lostcancel.go (60%)
 create mode 100644 go/analysis/passes/lostcancel/lostcancel_test.go
 create mode 100644 go/analysis/passes/lostcancel/testdata/src/a/a.go
 delete mode 100644 go/analysis/passes/vet/assign.go
 delete mode 100644 go/analysis/passes/vet/buildtag.go
 delete mode 100644 go/analysis/passes/vet/rangeloop.go
 delete mode 100644 go/analysis/passes/vet/testdata/asm/asm1.s
 delete mode 100644 go/analysis/passes/vet/testdata/asm/asm2.s
 delete mode 100644 go/analysis/passes/vet/testdata/asm/asm3.s
 delete mode 100644 go/analysis/passes/vet/testdata/asm/asm5.s
 delete mode 100644 go/analysis/passes/vet/testdata/asm/asm6.s
 delete mode 100644 go/analysis/passes/vet/testdata/asm/asm7.s
 delete mode 100644 go/analysis/passes/vet/testdata/asm8.s
 delete mode 100644 go/analysis/passes/vet/testdata/buildtag/buildtag.go
 delete mode 100644 go/analysis/passes/vet/testdata/buildtag/buildtag_bad.go
 delete mode 100644 go/analysis/passes/vet/testdata/lostcancel.go
 create mode 100644 go/packages/packagescgo_test.go
```

## 一些设置
#### autoSave
请设置为代码输入自动保存, 总按`Crtl+S`, 不心疼自己的手指, 也要心疼下自己的键盘. [传送门](https://blog.csdn.net/westlonly/article/details/78048049)   
