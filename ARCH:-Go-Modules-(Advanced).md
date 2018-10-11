## 安装
#### 安装go1.11
* windows
* linux/mac
#### 安装go mod
* windows
* linux/mac

## 快速开始
* 编写一个简单的package，并标记tag v1.0.0
* 在示例程序中引用
* go mod初始化
* 编译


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
...
