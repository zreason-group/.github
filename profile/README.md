<p align="center">
  <img src="https://raw.githubusercontent.com/zreason-group/PocketAHUT/main/docs/public/logo.jpg" width="96" alt="口袋安小工 Logo" />
</p>

<p align="center">
  <h1 align="center">🏫 口袋安小工 · PocketAHUT</h1>
</p>

<p align="center">
  <strong>繁杂留给系统，简单留给你</strong><br/>
  告别卡顿冗杂教务系统，安工大学子的一站式校园服务平台
</p>

<p align="center">
  <a href="https://pocketahut.domye.top"><strong>📖 项目文档</strong></a>
  ·
  <a href="https://github.com/orgs/zreason-group/discussions">💬 讨论</a>
</p>

---

## ✨ 功能总览

| 模块 | 说明 | 前端 | iOS | Android |
|------|------|:----:|:----:|:----:|
| 📅 课程表 | 周课表查询、自定义课程 | ✅ | 🔨 | 🔨 |
| 📊 成绩查询 | GPA、学期成绩、绩点统计 | ✅ | 🔨 | 🔨 |
| 📝 考试安排 | 期末考试/补考时间查询 | ✅ | 🔨 | 🔨 |
| 🏫 空教室 | 实时空闲教室查询 | ✅ | — | — |
| ⚡ 电费查询 | 宿舍电费余额查询 | ✅ | — | — |
| 🍜 食堂 | 菜单查看、菜品比价 | ✅ | — | — |
| 🧺 洗衣机 | 洗衣设备状态监控 | ✅ | — | — |
| 🗺️ 校园地图 | 校内建筑位置导览 | ✅ | — | — |
| 📰 校园新闻 | 学校官网新闻聚合 | ✅ | — | — |
| 📚 图书馆 | 图书检索 | 🔜 | — | — |
| 🏃 体测成绩 | 体测数据查询 | ✅ | — | — |
| 🌙 晚寝签到 | 宿舍一键签到 | ✅ | — | — |

> ✅ 已上线  ·  🔨 开发中  ·  🔜 计划中

---

## 🧩 项目矩阵

<p align="center">

| 仓库 | 说明 | 技术栈 |
|------|------|--------|
| [**campus-frontend**](https://github.com/zreason-group/campus-frontend) | 微信小程序 / H5 前端 | `uni-app` `Vue 3` `TypeScript` `Pinia` |
| [**campus-ios**](https://github.com/zreason-group/campus-ios) | iOS 原生客户端 | `SwiftUI` `@Observable` |
| **campus-android** | Flutter Android 客户端 | `Flutter` `GetX` `Dio` |
| **campus-backend** | 后端 API 服务 | `Go` `Gin` `GORM` `Redis` |
| [**PocketAHUT**](https://github.com/zreason-group/PocketAHUT) | 项目文档 & 官网 | `VitePress` `Markdown` |

</p>

---

## 📈 项目统计

<p align="center">

| 仓库 | ⭐ Stars | 📝 总提交 | 🕐 最近提交 | 📦 体积 |
|------|:--------:|:--------:|:----------:|:------:|
| [campus-frontend](https://github.com/zreason-group/campus-frontend) | ![stars](https://img.shields.io/github/stars/zreason-group/campus-frontend) | ![commits](https://img.shields.io/github/commit-activity/t/zreason-group/campus-frontend?label=) | ![last](https://img.shields.io/github/last-commit/zreason-group/campus-frontend) | ![size](https://img.shields.io/github/repo-size/zreason-group/campus-frontend) |
| [campus-ios](https://github.com/zreason-group/campus-ios) | ![stars](https://img.shields.io/github/stars/zreason-group/campus-ios) | ![commits](https://img.shields.io/github/commit-activity/t/zreason-group/campus-ios?label=) | ![last](https://img.shields.io/github/last-commit/zreason-group/campus-ios) | ![size](https://img.shields.io/github/repo-size/zreason-group/campus-ios) |
| [PocketAHUT](https://github.com/zreason-group/PocketAHUT) | ![stars](https://img.shields.io/github/stars/zreason-group/PocketAHUT) | ![commits](https://img.shields.io/github/commit-activity/t/zreason-group/PocketAHUT?label=) | ![last](https://img.shields.io/github/last-commit/zreason-group/PocketAHUT) | ![size](https://img.shields.io/github/repo-size/zreason-group/PocketAHUT) |

</p>

<p align="center">
  <sub>👉 数据由 <a href="https://shields.io">shields.io</a> 实时生成 · 点击仓库名进入详情</sub>
</p>

### ⭐ Star History

<a href="https://www.star-history.com/#zreason-group/campus-frontend&zreason-group/campus-ios&zreason-group/PocketAHUT&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=zreason-group/campus-frontend,zreason-group/campus-ios,zreason-group/PocketAHUT&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=zreason-group/campus-frontend,zreason-group/campus-ios,zreason-group/PocketAHUT&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=zreason-group/campus-frontend,zreason-group/campus-ios,zreason-group/PocketAHUT&type=Date" />
  </picture>
</a>

---

## 🏗️ 架构

```
┌─────────────────────────────────────────────┐
│                  用户端                      │
│  ┌──────────┐ ┌────────┐ ┌────────────────┐ │
│  │ 小程序/H5 │ │  iOS   │ │ Android(Flutter)│ │
│  │ uni-app  │ │SwiftUI │ │    GetX+Dio     │ │
│  └────┬─────┘ └───┬────┘ └───────┬────────┘ │
└───────┼───────────┼──────────────┼───────────┘
        │           │              │
        └───────────┼──────────────┘
                    │  REST API
        ┌───────────▼──────────────┐
        │     campus-backend       │
        │   Go · Gin · GORM · JWT  │
        │   PostgreSQL · Redis          │
        └───────────┬──────────────┘
                    │
        ┌───────────▼──────────────┐
        │     学校内部系统          │
        │  教务 · 电费 · 一卡通 · 图书馆 │
        └──────────────────────────┘
```

---

## 👥 贡献者

感谢所有为项目做出贡献的开发者！

<a href="https://github.com/zreason-group/campus-frontend/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=zreason-group/campus-frontend" />
</a>

---

## 📄 开源协议

各仓库采用独立开源协议，详见对应仓库。

<p align="center">
  <sub>本项目为非官方学生开源项目，不代表安徽工业大学官方立场。</sub>
</p>
