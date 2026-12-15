
![项目图](https://tvax2.sinaimg.cn/large/006908GAly1hgn9zod1yuj30zk0hstmf.jpg)

<h1 align="center">✨ 抖音去水印作品下载 ✨</h1>
<div align="center">

[English](README-EN.md) | 简体中文

![Python v3.11.1](https://img.shields.io/badge/python-v3.11.1-orange?style=for-the-badge)
![Terminal: wt](https://img.shields.io/badge/Terminal-wt-blue?style=for-the-badge)


[![F2 Downloads](https://pepy.tech/badge/f2/month)](https://pepy.tech/project/f2)
[![PyPI version](https://badge.fury.io/py/f2.svg)](https://badge.fury.io/py/f2)

</div>


## GPT Plus / Pro 订阅渠道

<img src="docs/readme-assets/subscription-channel-red.png" alt="最近不少同学问 GPT Plus/Pro 怎么开更划算。分享一个自己在用的渠道：Potamos AI 商城。 GPT Plus $20 渠道价 ¥125，Pro $100 渠道价 ¥640，自动发货，库存实时更新，质保30天，掉订阅按天退差价。 走我的通道还能再省：Plus 减 2~3 元，Pro 减 5 元，支持闲鱼下单，有平台担保，售后更放心。 建议别碰来路不明的低价黑卡，避免封号或掉订阅。需要下单/咨询的直接私我微信 wuxiwubaiwan 或者闲鱼联系我 搜索 ”无锡五百万“ 学生想赚零花钱也可以联系我 推荐同学下单，优惠差价直接转你的利润。目前暂时没有推荐链接 但是只要推荐同学来利润就能兑现。" width="700" />

<p>
  <img src="docs/readme-assets/xianyu.jpg" alt="闲鱼商品截图" width="240" />
  <img src="docs/readme-assets/potamos-ai.png" alt="Potamos AI 商城商品截图" width="520" />
</p>

## 🚀 环境准备/Environment

> [![Microsoft 应用商店](https://tvax1.sinaimg.cn/large/006908GAly1hgn87jhad8j305001qa9y.jpg)](https://aka.ms/terminal)
>
> 旧的控制台无法很好适配，推荐使用Windows Terminal。
>
> [![Python v3.11.1](https://www.python.org/static/img/python-logo.png)](https://www.python.org/ftp/python/3.11.1/python-3.11.1-amd64.exe)
>
> Python3.11.1 低于该版本可能会有意外的错误
>

## 🧰 功能/Features

- DouYin 接口（全新Abogus）
	- ✅ 用户信息。
	- ✅ 查询用户信息。
	- ✅ 下载发布作品。
	- ✅ 下载收藏作品。
	- ✅ 下载收藏原声。
	- ✅ 下载喜欢作品。
	- ✅ 下载图集作品。
	- ✅ 下载短剧作品。
	- ✅ 下载作品封面。
	- ✅ 下载作品文案。
	- ✅ 下载作品原声。
	- ✅ 下载直播。
	- ✅ 下载合集作品。
	- ⌛  下载关注作品。
	- ✅ 关注用户信息。
	- ✅ 粉丝用户信息。
	- ✅ 下载好友作品。
	- ✅ 下载首页推荐作品。
	- ✅ 下载相关推荐作品。
	- ⌛  提取评论。
	- ✅ 详细直播间信息。
	- ✅ 关注用户开播状态。
	- ✅ 直播间弹幕负载数据。
	- ✅ 直播间弹幕采集。
	- ✅ 详细用户信息。

- TikTok 接口
	- ✅ 下载发布作品。
	- ✅ 下载收藏作品。
	- ✅ 下载喜欢作品。
	- ✅ 下载图集作品。
	- ✅ 下载作品封面。
	- ✅ 下载作品文案。
	- ✅ 下载作品原声。
	- ✅ 下载播放列表。
	- ✅ 下载合集作品。
	- ✅ 下载搜索作品。
	- ⌛  下载关注作品。
	- ⌛  下载好友作品。
	- ⌛  下载推荐作品。
	- ⌛  下载相关推荐作品。
	- ⌛  提取评论。
	- ✅ 详细直播间信息。
	- ✅ 直播间开播状态。
	- ⌛ 直播间弹幕发言。
	- ✅ 详细用户信息。


- 异步下载
	- ✅ 同时处理和下载多个作品，提高效率。
	- ✅ 异步线程，减轻系统压力减少接口出错。
	- ✅ 网络并发数，减少被服务器校验。
	- ✅ 超时重试设置，降低采集错误率。

- Cookie
	- ✅ 使用--auto-cookie自动从浏览器获取cookie。

- 接口数据模型
	- ✅ 开箱即用的接口参数配置，提供完整参数生成。

- 接口数据过滤器
	- ✅ 通过过滤接口数据，提高采集与数据处理效率。

- 更多功能
    - ✅ 长短链解析。
	- ✅ 自定义保存目录。
	- ✅ 是否下载原声。
	- ✅ 是否下载封面。
	- ✅ 是否下载文案。
	- ✅ 单次下载作品数量。
	- ✅ 单次返回作品数量。
	- ✅ 自定义文件名模板。
	- ✅ 代理设置。
	- ✅ 指定下载时间区间。
	- ✅ 提取单个/列表用户id。
	- ✅ 提取单个/列表作品id。
	- ✅ 提取单个/列表合集id。
	- ✅ 提取单个/列表直播间rid。
	- ✅ 原声json歌词转lrc歌词。
	- ⌛ 设定下载作品点赞阈值。
	- ⌛ 设定下载作品播放阈值。


- 多用户配置
	- ✅ 对不同用户建立不同配置与不同的下载模式。
	- ✅ 灵活的cli模式，方便用户快速切换配置。
	- ⌛  灵活的webui模式，方便用户快速切换配置。

- 版本更新
	- ✅ 全新开发 F2 依赖pip进行升级
	- ✅ 自动检查 pypi 上的最新版本

- 文件检查
	- ✅ 下载文件前检查文件是否已经存在，避免重复下载。
	- ⌛ 添加”黑名单“，不检查这些作品是否存在。

- 命令行交互
	- ✅ 提供cli模式与开发者模式
	- ⌛  提供webui模式
	- ⌛  提供本地接口转发，方便部署调用。

- 自动重命名
	- ✅ 无需关心用户是否改名，从而造成重复下载。
	- ⌛  无需关心作品是否改文案，从而造成重复下载。

- 本地加密参数调用
	- ✅ ABogus(dy)
	- ✅ XBogus(dy、tk)
	- ✅ verifyFp(dy)
	- ✅ s_v_web_id(dy)
	- ✅ ttwid(dy、tk)
	- ✅ web_id(dy)
	- ✅ _signature(dy)
	- ✅ x-tt-params(tk)
	- ✅ msToken(dy、tk)
	- ✅ odin_tt(tk)
	- ✅ device_Id(tk)


## 💡 待办/ToDo

- 创建自动化任务


## 🖥 支持的操作系统/Supported Operating Systems

<details>
<summary> TikTokDownload 1.6 / F2 0.0.1.6-pw2 支持的操作系统列表 </summary>

- Windows 11
- Windows 10 版本 1809（OS 内部版本 17763）或更高版本
- macOS Monterey（12.0）或更高版本
- macOS Big Sur（11.0）或更高版本
- macOS Catalina（10.15）或更高版本
- Ubuntu 20.04 LTS 或更高版本
- Debian 10 或更高版本
- CentOS 7 或更高版本
- Fedora 34 或更高版本
- Deepin (UOS) 20 或更高版本

</details>


## 📥 安装与运行/Installation and Running

1. **📦 安装/Installation**

	```bash
	python -m pip install f2
	```

2. **▶️ 运行/Running**

	运行 `f2 --help` 查看应用和配置选项。

3. **🔬 测试/Test**

	在 F2 安装目录打开终端运行，如果配置正确那么你不会看见报错。
	```bash
	python -m pytest
	```

## 📸 运行过程/Running Process

<details>
  <summary> 🎬 无配置文件扫码登录 </summary>

https://user-images.githubusercontent.com/40727745/fc1e6c46-d0c3-4f2a-a4a5-ca3d781e7d11

 </details>

<details>
  <summary> 🎬 主页作品下载 </summary>

https://user-images.githubusercontent.com/40727745/12c21d55-b629-485a-b904-54d86341c371

 </details>

## 🗂️ 项目结构/Folder

<details>
<summary>📁 目录</summary>

```bash
├─ .github
│   └─ ISSUE_TEMPLATE
│       ├── --------.md
│       └── -------.md
│
├─ API
│   ├── TikTokTool.txt
│   ├── user_base_info.json
│   ├── user_post_delete.json
│   ├── user_post_detail.json
│   ├── user_post_info_image.json
│   ├── user_post_info_video.json
│   └── user_profile_info.json
│
├─ GUI(待重构)
│   ├── Main.ui
│   ├── preview.png
│   ├── README-EN.md
│   ├── README.md
│   ├── requirements.txt
│   ├── resource.py
│   └── Resource.qrc
│
└─ Server
    └─ algorithm
        ├── build-win.bat
        ├── package.json
        ├── requirements.txt
        ├── Server.py
        ├── Server.txt
        ├── s_v_web_id.js
        ├── s_v_web_id.py
        ├── x-bogus.js
        └── x-tt-params.js
│
├─ .gitignore
├─ Banner.png
├─ build-win.bat
├─ Dockerfile
├─ LICENSE
├─ f2-logo.ico
├─ README-EN.md
├─ README.md
├─ requirements.txt
├─ run-server.bat
├─ run-server.sh
├─ TikTokTool.py
├─ version
└─ _config.yml

```

</details>


## ⚖️ 免责声明/Disclaimer

此项目不出售、共享、加密、上传、研究任何个人信息。此项目及其相关代码仅供学习与研究使用，不构成任何明示或暗示的保证。使用者因使用此项目及其代码可能造成的任何形式的损失，作者不承担任何责任。

## 公众号

<p align="center">
  <img src="docs/readme-assets/wechat-official-account.png" alt="江湖事真有趣公众号二维码" width="420" />
</p>

<p align="center"><strong>关注公众号 江湖事真有趣</strong></p>
<p align="center">本公众号只作为本人的额外联系方式，不作为知识分享</p>

## 赞赏

<p align="center">
  <img src="docs/readme-assets/alipay-appreciation.jpg" alt="支付宝赞赏二维码" width="280" />
</p>

<p align="center">您的赞赏是我更新的最大动力</p>
