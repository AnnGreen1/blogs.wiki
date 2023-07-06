原文链接：https://nvm.uihtm.com/
### nvm是什么

nvm全英文也叫node.js version management，是一个nodejs的版本管理工具。nvm和n都是node.js版本管理工具，为了解决node.js各种版本存在不兼容现象可以通过它可以安装和切换不同版本的node.js。

### nvm下载

可在点此在[github](https://github.com/coreybutler/nvm-windows/releases)上下载最新版本,本次下载安装的是windows版本。目前最新版本v1.1.10,更新日期：2022-11-01。

*   下载链接：[nvm 1.1.10-setup.zip](https://nvm.uihtm.com/nvm-1.1.10-setup.zip)
*   网盘链接：[nvm 1.1.10-setup.zip](https://pan.baidu.com/s/12E7d46XLVxGOmTDevVB58g?pwd=ntfm)

* * *

### nvm安装

1. **卸载之前的node后安装nvm**, nvm-setup.exe安装版，直接运行nvm-setup.exe

![image.png](https://upload-images.jianshu.io/upload_images/26478343-34f1a3cd3a33da73.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


2.选择nvm安装路径

![image.png](https://upload-images.jianshu.io/upload_images/26478343-81f53155bad7f2e9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


3.选择nodejs路径

![image.png](https://upload-images.jianshu.io/upload_images/26478343-d2074b04777dcda1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


4.确认安装即可

![image.png](https://upload-images.jianshu.io/upload_images/26478343-161e6b56fd332c61.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


5.安装完确认

![image.png](https://upload-images.jianshu.io/upload_images/26478343-36e776a9d20f04ea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


打开CMD，输入命令 `nvm` ，安装成功则如下显示。可以看到里面列出了各种命令，本节最后会列出这些命令的中文示意。

* * *

### nvm命令提示

*   `nvm arch`：显示node是运行在32位还是64位。
*   `nvm install <version> [arch]` ：安装node， version是特定版本也可以是最新稳定版本latest。可选参数arch指定安装32位还是64位版本，默认是系统位数。可以添加--insecure绕过远程服务器的SSL。
*   `nvm list [available]` ：显示已安装的列表。可选参数available，显示可安装的所有版本。list可简化为ls。
*   `nvm on` ：开启node.js版本管理。
*   `nvm off` ：关闭node.js版本管理。
*   `nvm proxy [url]` ：设置下载代理。不加可选参数url，显示当前代理。将url设置为none则移除代理。
*   `nvm node_mirror [url]` ：设置node镜像。默认是https://nodejs.org/dist/。如果不写url，则使用默认url。设置后可至安装目录settings.txt文件查看，也可直接在该文件操作。
*   `nvm npm_mirror [url]` ：设置npm镜像。https://github.com/npm/cli/archive/。如果不写url，则使用默认url。设置后可至安装目录settings.txt文件查看，也可直接在该文件操作。
*   `nvm uninstall <version>` ：卸载指定版本node。
*   `nvm use [version] [arch]` ：使用制定版本node。可指定32/64位。
*   `nvm root [path]` ：设置存储不同版本node的目录。如果未设置，默认使用当前目录。
*   `nvm version` ：显示nvm版本。version可简化为v。

* * *

### 安装node.js版本

`nvm list available` 显示可下载版本的部分列表

![image.png](https://upload-images.jianshu.io/upload_images/26478343-8f4657684696112b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


`nvm install latest`安装最新版本 ( 安装时可以在上面看到 node.js 、 npm 相应的版本号 ，不建议安装最新版本)

![image.png](https://upload-images.jianshu.io/upload_images/26478343-e1ff3560445c208e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


`nvm install` 版本号 安装指定的版本的nodejs

![image.png](https://upload-images.jianshu.io/upload_images/26478343-9d123367162684e9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


* * *

### 查看已安装版本

`nvm list`或`nvm ls`查看目前已经安装的版本 （ 当前版本号前面没有 * ， 此时还没有使用任何一个版本，这时使用 node.js 时会报错 ）

![image.png](https://upload-images.jianshu.io/upload_images/26478343-a88d3318907a3dc4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


![image.png](https://upload-images.jianshu.io/upload_images/26478343-a78858e4caeae1c4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


* * *

### 切换node版本

`nvm use`版本号 使用指定版本的nodejs （ 这时会发现在启用的 node 版本前面有 * 标记，这时就可以使用 node.js ）

[图片上传失败...(image-233b4-1688647819917)]

* * *

### nvm切换国内镜像

如果下载node过慢或者安装失败，请更换国内镜像源, 在 nvm 的安装路径下，找到 settings.txt，设置node_mirro与npm_mirror为国内镜像地址。下载就飞快了~~

root: D:\nvm
path: D:\nodejs
nvm npm_mirror https://npmmirror.com/mirrors/npm/
nvm node_mirror https://npmmirror.com/mirrors/node/
或者：
node_mirror: https://npm.taobao.org/mirrors/node/
npm_mirror: https://npm.taobao.org/mirrors/npm/

### 命令行切换(注意：请切换国内镜像后再安装node版本，否则会很慢)

##### 阿里云镜像

```
nvm npm_mirror https://npmmirror.com/mirrors/npm/
nvm node_mirror https://npmmirror.com/mirrors/node/
```

##### 腾讯云镜像

```
nvm npm_mirror http://mirrors.cloud.tencent.com/npm/
nvm node_mirror http://mirrors.cloud.tencent.com/nodejs-release/
```

打开链接查看可以node版本：https://registry.npmmirror.com/binary.html?path=node/
