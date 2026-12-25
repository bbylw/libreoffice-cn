> 注：`README.md` 收录 LibreOffice 项目 README 的译文；本文件记录站点自身的开发说明。

# LibreOffice 站点

一个以 **TanStack Start + Bun** 构建的 LibreOffice 内容站，介绍官方下载入口、六款应用、代码结构速览与社区参与方式。

内容依据 [libreoffice.org](https://www.libreoffice.org/)、[LibreOffice 官网简体中文版](https://zh-cn.libreoffice.org/) 与
[LibreOffice/core README](https://github.com/LibreOffice/core) 整理。

## 下载策略：站内不写死任何版本号

LibreOffice 的版本号按年份与月份编排（如 `26.8`），每半年一个主版本，其间是维护更新。
任何写死的版本化地址都会过期，也可能让读者装到过时版本。
因此全站没有一处版本号或版本化的安装包地址，所有下载入口都是与版本无关的官方页面，由官方页面给出当前稳定版：

| 入口 | 地址 |
| --- | --- |
| 简体中文官网下载页（站内主按钮目标） | https://zh-cn.libreoffice.org/download/ |
| 繁体中文官网下载页 | https://zh-tw.libreoffice.org/下載/ |
| 其他安装方式与旧版本 | https://www.libreoffice.org/download-other/ |
| 国内镜像（腾讯云） | https://mirrors.cloud.tencent.com/libreoffice/libreoffice/stable/ |
| 旧版本归档 | https://downloadarchive.documentfoundation.org/libreoffice/old/ |

安装格式只列日常会用到的四种（Flatpak、Snap、移动端、在线版），各自指向 `download-other` 页的对应小节；源代码与预发布版归入开发者指南，下载页不堆入口。

站内的「最近几个版本带来了什么」只列代表性变化，并把完整清单交给官方发行注记页面。

## 技术栈

| 关注点 | 选型 | 版本 |
| --- | --- | --- |
| 框架 | TanStack Start（全栈 React，文件式路由 + SSR） | 1.170.3 |
| 路由 | TanStack Router（代码分割、预加载、滚动恢复） | 1.172.1 |
| UI | React | 19.3.1 |
| 打包 | Vite + Rolldown + nitro 预设 | 8.4.6 |
| 语言 | TypeScript（`tsc --noEmit` 参与 build） | 7.1.2 |
| 样式 | Tailwind CSS v4（`@theme inline` CSS 变量主题） | 4.3.5 |
| 动效 | Motion（Framer Motion 的继任者） | 15.0.3 |
| 图标 | Phosphor Icons | 2.1.10 |
| 字体 | 自托管 Fontsource 变量字体（Outfit / Noto Sans SC / JetBrains Mono） | 5.3.x |
| 运行时与包管理 | Bun | 1.5.0 |

## 运行

```bash
bun install
bun dev        # 默认 http://127.0.0.1:5173
bun run build  # 产出 .output/，并跑一次 tsc --noEmit
bun start      # 以 bun 运行生产构建的 nitro 服务
```

`vite.config.ts` 只把开发服务器绑到 `127.0.0.1`，端口沿用 Vite 默认值，需要改端口时在命令行传 `--port`。
生产服务端口通过环境变量覆盖：`$env:PORT="5180"; bun start`。

## 部署

GitHub Actions 按 `NITRO_PRESET=github_pages` 构建，产物在 `.output/public`，由 Pages 发布，自定义域写在 `public/CNAME`。
工作流保持官方双 job 结构：`build` 只产出 artifact，`deploy` 只调用 `actions/deploy-pages`。
Bun 版本在工作流里写死，与 `package.json` 的 `packageManager` 字段一致，避免本地与 CI 产物漂移。

## 路由

| 路径 | 说明 |
| --- | --- |
| `/` | 首页：首屏、六款应用、选择理由、近期新功能、下载说明、代码结构、社区与评价 |
| `/download` | 官方下载入口、国内镜像、其他安装格式、版本与语言包说明、系统要求 |
| `/develop` | 两条开发路径、关键模块、`#include` 规则、求助渠道 |
| `/community` | 入门面谈、七个贡献方向、社区活动、官方账号 |
| 未匹配 | 404 页 |

## 目录

```
src/
  components/      页头、页脚、品牌标志、主题切换、入场动效、404 与错误边界
  data/            纯数据：下载入口、六款应用、模块说明、系统要求、社区信息
  routes/          文件式路由，每个路由自带 head()（标题、描述、OG）
  styles/app.css   设计令牌（颜色、字体、圆角）、深浅主题、基础样式
  router.tsx       路由器装配
public/media/      站点使用的真实素材（应用截图、插图、社区照片、社交图标）
```

## 设计约定

- **单一强调色**：取自品牌绿 `#18a303`。图形用原色，文字链接用 `--brand-ink`（浅色 `#0e6a02`、深色 `#58c81f`，对比度满足 WCAG AA），按钮底统一用 `--brand-bg`。
- **形状系统**：卡片 16px、控件 10px，仅版本徽标使用胶囊形。
- **深浅主题**：`<html data-theme>` 驱动，内联脚本在首帧前决定主题，避免闪烁；切换结果写入 localStorage。
- **动效**：只动 `transform` 与 `opacity`，全部通过 `useReducedMotion()` 尊重 `prefers-reduced-motion`。
- **文案**：全站零破折号；中文标点统一使用全角。

## 数据来源

- 下载入口全部为与版本无关的官方页面（官网简体中文下载页、繁体中文下载页、其他安装方式、腾讯云镜像、旧版本归档），已逐个校验返回 200。
- 系统要求取自 LibreOffice/core README 的「构建链与运行时基线」，与具体发行版无关；运行侧另附官方系统要求页。
- 模块说明取自同一份 README 的「代码中的关键部分」。
- 截图与插图来自 libreoffice.org 官方媒体目录（CC BY-SA 3.0）。

## 许可

本站为 LibreOffice 内容整理站点，非 LibreOffice 官方站点。内容采用知识共享 署名相同方式共享 3.0
许可；LibreOffice 源代码以 Mozilla 公共许可证 2.0 授权。「LibreOffice」与「The Document
Foundation」是其各自所有者的注册商标。
