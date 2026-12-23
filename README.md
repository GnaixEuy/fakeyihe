<div align="center">

# fakeyihe · 仿益禾堂小程序

微信小程序课程大作业：模仿益禾堂的点单流程，从选门店、看菜单、选规格到查看订单。

![微信小程序](https://img.shields.io/badge/微信小程序-基础库%202.24.5-07C160?logo=wechat&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

</div>

> [!NOTE]
> 这是个人课程作业，与益禾堂官方无关，仅供学习交流。品牌名称、标识和图片的权利归原权利人所有。

## 目录

- [功能](#功能)
- [技术栈](#技术栈)
- [运行项目](#运行项目)
- [后端接口](#后端接口)
- [项目结构](#项目结构)
- [已知限制](#已知限制)
- [许可证](#许可证)

## 功能

| 页面 | 路径 | 内容 |
| --- | --- | --- |
| 首页 | `pages/index` | 轮播图、会员卡片、点单入口、活动横幅 |
| 点单（门店列表） | `pages/store` | 获取当前位置并显示地图，列出门店的地址、营业时间、状态和距离，点门店进入菜单 |
| 菜单 | `pages/menu` | 左侧分类、右侧商品；弹窗选择加奶、温度、甜度；切换自提 / 外送 |
| 订单 | `pages/order` | 展示后端返回的订单 |
| 我的 | `pages/me` | 微信授权登录、积分与优惠券卡片、常用入口 |
| 登录 | `pages/login` | 获取微信头像昵称，保存在本地缓存 |
| 网页 | `pages/webview` | 从首页横幅打开的内嵌网页 |

购物车、结算和支付没有实现，详见[已知限制](#已知限制)。

## 技术栈

- 微信小程序原生框架，TypeScript 与 JavaScript 混用，样式用 Sass
- TypeScript 和 Sass 由微信开发者工具的编译插件处理，没有单独的构建命令
- 轮播、标签栏、侧边栏、商品列表、弹窗等组件都是自己写的，在 `miniprogram/components`
- 依赖里有 Vant Weapp、MobX 和 miniprogram-computed，但目前的页面没有用到

## 运行项目

### 1. 准备环境

- [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)
- 一个自己的小程序 AppID
- 一个监听 `http://localhost:1337` 的后端。仓库里不含后端代码，需要按[后端接口](#后端接口)自行提供；没有后端时，门店、菜单和订单没有数据

### 2. 克隆仓库

```bash
git clone https://github.com/GnaixEuy/fakeyihe.git
```

npm 依赖及其构建产物已经随仓库提交，不需要再执行 `npm install` 或「构建 npm」。

### 3. 导入并编译

1. 在微信开发者工具中导入仓库根目录（`project.config.json` 所在目录），把 AppID 换成自己的。
2. 如果提示插件未授权，删掉 `miniprogram/app.json` 里的 `plugins` 字段。其中的地图选点插件只做了声明，代码没有调用。
3. 启动后端，点「编译」。

本地调试要关闭合法域名校验，`project.private.config.json` 已经设置好（`urlCheck: false`）。如果请求仍被拦截，在「详情 › 本地设置」中勾选「不校验合法域名」。

### 修改后端地址

地址写死在下面四个文件里，换地址时要一起改：

- `miniprogram/api/request.ts`
- `miniprogram/components/goods-list/index.wxml`
- `miniprogram/components/goods-detail/index.wxml`
- `miniprogram/pages/order/index.wxml`

真机上的 `localhost` 指向手机自己，真机调试要换成手机能访问到的地址。

## 后端接口

三个接口都是 `GET`，直接返回 JSON 数组。下面的字段根据前端代码整理：

| 接口 | 用途 | 使用页面 |
| --- | --- | --- |
| `/stores` | 门店列表 | 点单 |
| `/drinks` | 分类及其商品 | 菜单 |
| `/orders` | 订单列表 | 订单 |

请求会带上 `miniprogram/api/request.ts` 中写死的 `Authorization` 令牌。它已在 2022 年 7 月过期，如果后端要校验身份，需要换成自己的令牌。

<details>
<summary>返回数据示例</summary>

`GET /stores`，`status` 取 `OPENING`（营业中）或 `CLOSED`（已关闭），`distance` 单位为 km：

```json
[
  {
    "name": "示例门店",
    "address": "示例路 1 号",
    "opening_time": "10:00-22:00",
    "status": "OPENING",
    "distance": 0.6
  }
]
```

`GET /drinks`，`icon` 需要完整地址，`image[].url` 是相对后端的路径；`milk` 为空数组时不显示加奶选项：

```json
[
  {
    "name": "奶茶",
    "icon": "http://localhost:1337/uploads/icon.png",
    "menus": [
      {
        "name": "示例奶茶",
        "desc": "商品描述",
        "price": 10,
        "image": [{ "url": "/uploads/drink.png" }],
        "milk": [{ "name": "鲜牛奶" }]
      }
    ]
  }
]
```

`GET /orders`，`size` 为 `0` 显示中杯，其他值显示大杯；`imgUrl` 是相对后端的路径：

```json
[
  {
    "menu_name": "示例奶茶",
    "size": 0,
    "milk_option": ["鲜牛奶"],
    "imgUrl": "/uploads/drink.png"
  }
]
```

</details>

## 项目结构

```text
.
├── miniprogram/
│   ├── api/               # 请求封装与门店、商品、订单接口
│   ├── assets/            # 图标与图片
│   ├── components/        # 自定义组件
│   ├── miniprogram_npm/   # npm 构建产物
│   ├── pages/             # 页面
│   ├── style/             # Sass 主题变量
│   ├── utils/             # 腾讯位置服务 SDK
│   ├── app.json           # 页面、标签栏、权限与插件配置
│   └── app.ts
├── typings/               # 类型声明
├── project.config.json    # 开发者工具项目配置
└── tsconfig.json
```

## 已知限制

作业做到演示点单流程为止，以下部分没有完成或用的是固定数据：

- **购物车**：点「加入购物车」只会关闭弹窗，不保存商品，合计金额也不会变化；「去结算」没有绑定事件。
- **门店**：收起地图、搜索、导航、拨打电话和门店标记没有实现；距离由后端返回，不按当前位置计算。
- **订单**：「当前订单 / 历史订单」切换后内容不变；门店名、状态、甜度、价格和件数是固定文字。
- **我的**：积分和优惠券数量是固定值，下方各入口点击后没有反应。
- **登录**：使用 `wx.getUserProfile`，基础库 2.27.1 及以上只会返回匿名头像和昵称；没有对接后端登录。
- **定位**：`app.json` 没有在 `requiredPrivateInfos` 中声明 `getLocation`，新版微信下需要补上才能正常定位。
- **网页**：地址固定，不读取跳转时传入的 `url` 参数。

## 许可证

代码以 [Apache License 2.0](LICENSE) 开源，不包含仓库中的第三方品牌素材。
