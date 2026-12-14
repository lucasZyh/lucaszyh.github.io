---
title: anaconda卸载
tags: 笔记
categories: 笔记
abbrlink: 17e3fb48
date: 2023-04-10 23:31:51
updated: 2023-04-10 23:38:40
---

一、以管理员身份运行Anaconda Prompt

二、查看anaconda的环境信息

```python
conda info --envs
```

三、删除除base外的其他环境

```python
conda remove -n your_env_name(虚拟环境名称) --all
```

四、下载anaocnda-clean包

```python
conda install -c anaconda anaconda-clean
```

五、输入以下指令

```python
anaconda-clean --yes
```

执行这个指令会生成一个backup file，这个文件在之后可以删除掉

六、使用卸载程序卸载

运行在anaconda安装路径下的`Uninstall-Anaconda3.exe`

七、直接删除剩余的文件夹



解决python的pip安装opencv非常慢的问题：
opencv-python文件比较大，用以下命令：
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple opencv-python

当然，安装其他包，可以用：
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple xxxxxx
其中xxxxxx就是要安装的包

这里使用的清华大学的镜像包，速度比较快，相比于翻墙等其他方法，简单很多。
