# Go, 我来了!
写这篇wiki的时候, 恰好go刚刚发行了go1.11.1, 正好可以尝试一波. go1.11系列是个比较重要的版本, 因为它开始尝试推广一种新的包管理方式: Modules, 来解决长期困扰go的依赖包管理问题. 本wiki将围绕着`写go代码之前需要做哪些准备工作`展开, 而使用的go版本, 为go1.11.1.

## 序
环境变量的表达, 不同操作系统不同. 文章中会以`$linux/macOS`(`%windows%`)方式表达: 如:`$GOPATH`(`%GOPATH%`) 

## 安装GO
[go官方下载地址](https://golang.org/dl/)(需要科学上网)

go的资源包分为3类, 列表中也会注明:
* Source: 类似`go1.11.1.src.tar.gz`. 这种包一般不需要太关心, 应该是为了提供给某些比较少见的操作系统的使用者自行编译的. (好吧, 我承认我不知道这玩意怎么使)
* Archive: 归档文件, 类似`go1.11.1.linux-amd64.tar.gz`. 这种包的处理方式:
  * 需要解压到一个目录.
  * 指定`$GOROOT`(`%GOROOT%`), 即刚才解压的目录, 值即为目录的路径.
  * 将`$GOROOT/bin`(`%GOROOT%\bin`)添加到`$PATH`(`%PATH%`)中
* Installer: 最爱的"下一步下一步下一步~"的安装包, 很省心

## [linux, macOS, FreeBSD] Archive 安装模板:
```
$ sudo tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz
```
在`/etc/profile`或者`$HOME/.profile`中加入一行: 
```
export PATH=$PATH:/usr/local/go/bin
```
执行source操作
```
$ source $HOME/.profile.
```

## 环境变量GOPATH
老版本的go都需要手动添加`$GOPATH`(`%GOPATH%`), go1.11.1提供了默认的值, 为`$USERPROFILE/go`(`%USERPROFILE%\go`). 我们也可以手动设置一个, 也可以设置多个.   
设置一个的时候, 要与`$GOROOT`(`%GORPPT%`)区分开, 不要相同  
设置多个的时候, 需要设置`$GOBIN`(`%GOBIN%`), 一般为`$GOPATH`(`%GOPATH%`)第一个目录下的bin目录. 然后再将`$GOBIN`(`%GOBIN%`)添加到`$PATH`(`%PATH%`)中 

#### 测试你的安装是否成功
```
$ go version
```

## 参考资料
[Go安装](https://golang.org/doc/install)






