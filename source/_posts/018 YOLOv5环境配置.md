---
title: YOLOv5环境配置
tags: YOLOv5
categories: 人工智能
abbrlink: 740e640d
date: 2023-09-27 16:29:38
updated: 2023-11-03 22:51:31
---

# 0 安装Anaconda和pycharm

略....

# 1 创建YOLOv5虚拟环境

1. 找到安装好的Anaconda，打开Anaconda Prompt

![image-20230803101924719](https://s2.loli.net/2023/08/04/cIxaj96ok3PnHKr.png)

2. 在命令面板中输入一下代码

```python
conda create -n yolov5 python=3.8
```

3. 输入y

![image-20230803102327811](https://s2.loli.net/2023/08/04/LwPa3iHYZW5VfMh.png)

4. 出现下图表示创建完成

![image-20230803102701943](https://s2.loli.net/2023/08/04/vuSCEOUj9rbmtkG.png)

5. 输入`activate yolov5`激活环境（该窗口不要关闭）

![image-20230803102913344](https://s2.loli.net/2023/08/07/saScyDgdxXbCvht.png)

# 2 安装pytorch

## 2.1 查看电脑支持CUDA版本

1. 电脑桌面右键，打开`NVIDIA控制面板`

![image-20230803104408122](https://s2.loli.net/2023/08/07/mB2GzjK8UwEuMO4.png)

2. 在【帮助】菜单拦下，打开【系统信息】

![image-20230803104654479](https://s2.loli.net/2023/08/07/9omOnGSiL453zDh.png)

3. 在【组件】窗口，查看自己的CUDA支持版本

> 我这里最高支持11.4版本

![image-20230803104745264](https://s2.loli.net/2023/08/07/2VIYca8vbSEnzJM.png)

## 2.2 下载pytorch

1. 进入[PyTorch官网](https://pytorch.org/)，选择适合自己的版本

> 需要说明一下，30系列显卡，必须安装11以上的版本，10版本不再支持

![image-20230803105038763](https://s2.loli.net/2023/08/07/CEAJZv1g8X3PWIh.png)

2. 这里我选择安装11.3版本

![image-20230803105338301](https://s2.loli.net/2023/08/07/Xzv1tQO9V7cueHC.png)

3. 在开始之前，先将pip下载切换为国内镜像（在 pip install 后面添加 -i https://pypi.tuna.tsinghua.edu.cn/simple）

> 这里选择[清华源](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)，临时镜像，如果需要换成永久的，可以进清华源的官网根据提示进行切换

```python
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple torch==1.12.1+cu113 torchvision==0.13.1+cu113 torchaudio==0.12.1 --extra-index-url https://download.pytorch.org/whl/cu113
```

![image-20230803113738501](https://s2.loli.net/2023/08/07/jQ1T9Nhlbygqpie.png)

5. 内容有点大，耐心等待安装完成

> 出现successfully表示安装成功

![image-20230803114212772](https://s2.loli.net/2023/08/07/acS2lyI6Mq1TFHx.png)

# 3 下载yolov5源码

GitHub地址：[YOLOv5](https://github.com/ultralytics/yolov5)

> 国内GitHub访问慢，可以使用Watt Toolkit软件进行加速（这个不是梯子，免费的，加速功能强大）

1. 进入GitHub后，在右侧找到`releases`，进入下载zip(下载的v7)

![image-20230803120019909](https://s2.loli.net/2023/08/07/SQwKlC5j7py2rHx.png)

![image-20230803120109208](https://s2.loli.net/2023/08/07/GA2z9jOvRSTp58q.png)

2. 找一个文件夹，将下载的压缩包解压出来

![image-20230803120318830](https://s2.loli.net/2023/08/07/1fiDqH9ANCIEXBp.png)

# 4 PyCharm部署运行

1. 用PyCharm打开刚才解压出来的文件夹

![image-20230803122534135](https://s2.loli.net/2023/08/07/PwvMJhXaZRl7YxK.png)

2. 先不创建虚拟环境，进入后手动添加环境

![image-20230803122501998](https://s2.loli.net/2023/08/07/SFpRwrnB5gLVO6K.png)

![image-20230803171522945](https://s2.loli.net/2023/08/07/Y68pM7Lc4PFGkhi.png)

![image-20230803171544230](https://s2.loli.net/2023/08/07/ZKjb9lxw8TvNB5d.png)

![image-20230803171746039](https://s2.loli.net/2023/08/07/3hXgqnfO2s5r1Q7.png)

3. 打开`requirements.txt`文件，将下图所示的部分进行修改

![image-20230803122939899](https://s2.loli.net/2023/08/08/NFDpHfES3sGa8Kr.png)

4. 在 PyCharm打开终端，输入`activate yolov5`激活环境

![image-20230803123134358](https://s2.loli.net/2023/08/08/LyBAmdjfVx936Eq.png)

![image-20230803123159927](https://s2.loli.net/2023/08/08/5WGn4ZDwVLX7mbh.png)

5. 安装依赖环境

```python
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple  -r requirements.txt 
```

> 安装过程中，会出现一堆warring，这个不用管

出现下图所示内容代表安装成功

![image-20230803123654906](https://s2.loli.net/2023/08/08/slCTn9wmutEhMVI.png)

6. 运行测试

```python
python detect.py
```

到下图这一步，下载较慢，这时可以将下载地址复制下来，在浏览器上下载

![image-20230803123957619](https://s2.loli.net/2023/08/08/d1E3cofIl2FTDS5.png)

输入Ctrl+C，结束命令行下载任务

![image-20230803124314690](https://s2.loli.net/2023/08/08/JewrKEIBymhvXx2.png)

将刚才下载的文件放到文件夹下，然后在pycharm命令行中重新执行`python detect.py`

![image-20230803124412661](https://s2.loli.net/2023/08/08/pfbGe6kLyvaUdZH.png)

出现下图信息，表示环境搭建成功

![image-20230803124535603](https://s2.loli.net/2023/08/08/pa4IsBnG81LMgNW.png)

打开runs文件夹夹，监测效果如图所示

![image-20230803124711601](https://s2.loli.net/2023/08/08/ogXMku6E5L9JFBz.png)
