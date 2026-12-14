---
title: OpenClaw从入门到卸载(macos+千问api+QQ)
tags:
  - OpenClaw
  - AI
categories: 人工智能
abbrlink: 2b333c29
date: 2026-12-14 23:37:00
updated: 2026-12-14 23:37:00
---

## 环境配置（可以直接跳过）

### 1. 安装 **Homebrew**

官方安装命令：

```Plain
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

国内镜像源安装（推荐）：

```Plain
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```

- 通过清华大学下载 brew
- 配置国内软件下载源时，选中中科大源

重启终端后，输入 `brew -v`，输出版本号，表示安装成功

### 2. 安装 node

根据官方文档，要求node版本 `>= 22`

输入命令安装node：

```
brew install node
```

检查版本：
```
node -v 
```

## 一、安装 openclaw

**一定要从官方安装最新版！！！**

[OpenClaw — Personal AI Assistant](https://openclaw.ai/)

这个是官方提供的一键安装脚本（仅限mac和Linux，Windows不建议 ），安装过程中请保持网络通畅

```
curl -fsSL https://openclaw.ai/install.sh | bash
```


![image-20260312133009867](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000820.png)
### 1. 快速开始

在 Onboarding mode 中，选中 Quickstart 方式

![image-20260312133307053](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000821.png)

### 2. 选择模型

- 还是推荐国内的模型，因为国内一般比较便宜而且方便，同时还有免费额度

- 这里推荐使用阿里的千问（Qwen），直接扫描二维码就可以使用，每天2000。

- 如果有阿里百炼的api，可以在这里先选择跳过，因为在这里不能直接配置千问的api。（学生推荐！有300代金券）

![image-20260312134116838](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000822.png)

### 3. 选择模型提供商

这里选中【**All providers**】

### 4. 默认模型

选择【**Keep current**】

![image-20260312134800405](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000823.png)

### 5. 聊天方式（后面配置为QQ）

选择【**Skip for now**】，先不配置，后面配置QQ进行聊天。

![image-20260312135015807](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000824.png)

### 6. 搜索服务

这里也跳过

![image-20260312135213865](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000825.png)

### 7. 安装技能包

这里，选【YES】，然后安装【clawhub】（按空格选择，回车安装），使用【npm】安装

![image-20260312135526628](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000826.png)

后面询问的所有配置全部选【NO】

![image-20260312135640478](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000827.png)

### 8. 启用hooks

四个全【按空格】选中，然后回车即可。

![image-20260312140118450](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000828.png)

### 9. 使用Webui

![image-20260312140340212](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000829.png)

## 二、配置千问API

1. 在打开的网页页面中，在左侧菜单栏中依次选择：**配置** **>** **RAW**（或**Config** **>** **RAW**）

![image-20260312141004176](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000830.png)

2. 替换原`"agents": {...},`部分，并将 `DASHSCOPE_API_KEY` 替换为[百炼 API Key](https://help.aliyun.com/zh/model-studio/openclaw?mode=pure#d6838ddcc5b59)。

```
  "models": {
    "mode": "merge",
    "providers": {
      "bailian": {
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
        "apiKey": "DASHSCOPE_API_KEY",
        "api": "openai-completions",
        "models": [
          {
            "id": "qwen3.5-plus",
            "name": "qwen3.5-plus",
            "reasoning": false,
            "input": ["text", "image"],
            "contextWindow": 1000000,
            "maxTokens": 65536
          },
          {
            "id": "qwen3-coder-next",
            "name": "qwen3-coder-next",
            "reasoning": false,
            "input": ["text"],
            "contextWindow": 262144,
            "maxTokens": 65536
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "bailian/qwen3.5-plus"
      },
      "models": {
        "bailian/qwen3.5-plus": {},
        "bailian/qwen3-coder-next": {}
      }
    }
  },
```

3. 配置完成后，单击右上角 **Save** 保存配置，单击 **Update**



## 三、接入QQ

1. QQ扫码登录，[快速注册创建QQ机器人](https://q.qq.com/qqbot/openclaw/login.html)

2. 创建机器人，可以修改名称

![image-20260312142446214](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000831.png)

3. 依次复制，页面中的三条命令到终端中执行

4. 在网页的左侧菜单栏中选择【频道】，查看是否接入，

![image-20260312143405744](https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/202612150000832.png)

## 四、卸载OpenClaw

Mac版本：
```
openclaw gateway stop
openclaw gateway uninstall
rm -rf "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
npm rm -g openclaw || pnpm remove -g openclaw
rm -rf /Applications/OpenClaw.app
```
