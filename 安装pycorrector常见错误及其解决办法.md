安装pycorrector常见错误及其解决办法
424 次浏览 分类：学习教程

项目有用到错字识别基于Python，vc++14，kenlm、pycorrector
安装中遇到不愉快点，及其解决方法分享大家，共勉

首先进行
pip install pycorrector直接安装

可能出错1：error: Microsoft Visual C++ 14.0 is required. Get it with “Microsoft Visual C++ Build
解决：就是缺少编译器安装VS工具即可，14及其以上版本都可以，（网一顿乱下，还没解决）如下提供比较边界方便。链接：https://pan.baidu.com/s/1jxmG_nG4suik7qbg_Kb55Q 提取码：mgao

错误2：ModuleNotFoundError:No module Named ‘pypinyin’
解决：pip install pypinyin 安装pypinyin模块

错误3：ImportError: No module named ‘kenlm’
解决：下载的kenlm包：（github上就有直接下）https://github.com/kpu/kenlm/archive/master.zip，然后在解压后的目录中安装python setup.py install。
要么安装成功，要么就有下面问题（我遇到的）：
LINK : fatal error LNK1158: cannot run ‘rc.exe’
error: command ‘C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\BIN\x86_amd64\link.exe’ failed with exit status 1158
解决：拷贝两个文件到另一个目录（路径自己体会，我的是这样）
C:\Program Files (x86)\Windows Kits\8.1\bin\x86 中的rc.exe、rcdll.dll到C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin
ok，然后继续安装kenlm包；

继续安装pip install pycorrector，应该没问题了。
初写博客，为了自己也有可能尽量帮助其他人，共勉