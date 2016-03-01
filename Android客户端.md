## 说明

Android客户端使用的是Crosswalk，一种混合应用技术。

## 下载Crosswalk

<https://crosswalk-project.org/documentation/downloads.html>

`Android (ARM + x86)`版本即可。

## 配置Crosswalk环境

### Windows

<https://crosswalk-project.org/documentation/android/windows_host_setup.html>

### Linux

<https://crosswalk-project.org/documentation/android/linux_host_setup.html>

### Mac

可参考Linux。

## 生成Apk安装文件

运行下面的命令可得到安装包：
```
python make_apk.py --package=com.mysdnu.www --manifest=xwalk-mysdnu/manifest.json --enable-remote-debugging
```

相关参数可参考Crosswalk文档。

## 文件修改

相关的应用文件在`xwalk-mysdnu`目录下，主要是应用图标、闪屏和跳转网址。

## 说明

我在Linux和Mac下测试过，使用Crosswalk能够正常生成Apk应用，有两个版本，大多数手机使用Arm。

-EOF-