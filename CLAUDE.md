# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目定位

个人简历站 + 作品集站，域名 `yuzhupeng.top`（`CNAME`），通过 GitHub Pages 的 `gh-pages` 分支发布。技术栈是 vue-cli 2 模板（Vue 2.5 + Webpack 3 + Babel 6 + Less），样式体系用 Element UI 2 + iView 3。

详细开发规范（组件写法、命名、i18n、HTTP、部署流程）在 `.kiro/steering/project-standards.md`，改代码前先读它。

## 常用命令

```bash
npm run dev      # webpack-dev-server，默认 http://localhost:8080
npm run build    # 产物输出到 dist/，chunk 文件名带时间戳
npm run lint     # 目前会直接报错，见下文「已知损坏的脚本」
npm run unit     # 目前会直接报错，见下文
```

Node 22 下 `npm run build` 实测可正常工作，不需要降级到 Node 6。`build.bat` / `run.bat` 只是上面两条命令的封装。

### 已知损坏的脚本

- `npm run lint`：`.eslintrc.js` 的 `plugins: ['vue', html]` 引用了未定义的变量 `html`，加载配置即抛 `Error: html is not defined`。
- `npm run unit` / `npm test`：仓库里没有 `test/` 目录，也没装 jest。不要以为有测试可以跑，也不要顺手补一整套测试脚手架——先问。

## 部署（dist 是入库的）

`dist/` 被 git 跟踪。构建后要连同源码一起提交，否则线上不会变。

```bash
npm run build
git add . && git commit -m '...'
git subtree push --prefix dist origin gh-pages   # 或 gh-pages -d dist
```

注意：`npm run build` 会改动 `dist/index.html` 并把旧 hash 的 JS 文件替换成新 hash 的文件，一次构建会在工作区留下十来条增删——这是正常的，不是构建出错。

## 架构要点

### 1. 第三方库走全局 script + webpack externals

`index.html` 用 `<script>` 从 `static/libs/js/*.js` 引入 Vue / Vuex / Vue Router / Element UI / iView，`build/webpack.base.conf.js` 里把 `vue`、`vue-router`、`vuex`、`element-ui`、`iview`、`echarts` 配成 `externals`。

后果：源码里 `import Vue from 'vue'` 拿到的是全局变量，不打包进 bundle。**新增一个走 externals 的依赖时，必须在 `index.html` 加对应 script 标签**，否则运行时报错而构建不报错。`static/libs` 下的文件由 `download-libs.js` 从 CDN 拉取生成，也是入库的。

### 2. 单路由 + 页面内视图切换

`src/router/index.js` 是 `mode: 'history'`，只有一条 `/` 路由指向 `views/PersonProfile/personregion.vue`，其余走重定向。所谓「简历 / 作品集」两个页面，其实是 `personregion.vue` 里的 `viewMode: 'resume' | 'portfolio'` 用 `v-if` 切换的区块，不是两条路由。不要把它改造成多路由，除非确认要一并处理 GitHub Pages 的 404 回退问题。

- resume 分支：`left.vue`（左侧技能/信息）+ `personright.vue`（右侧项目），移动端换成 `mobilecontent.vue`。
- portfolio 分支：`views/Portfolio/portfolio.vue`（约 1000 行，含 dashboard / archive / ai 三个 tab）。

移动端判断是 UA 正则 + `window.innerWidth <= 768`，在两处各自实现（`personregion.vue`、`portfolio.vue`）。

### 3. 内容数据在 `src/config/index.js`，不在 i18n 里

`src/config/index.js`（3600+ 行）是项目经历的唯一数据源，`getProjectLists(locale)` 按 `'zh-CN' | 'en-US'` 返回 `projectlists_zh` / `projectlists_en` 两个平行数组。改项目经历 = 改这里的两份数据并保持结构一致（`title / company / startTime / summary / businessContext / painPoints / challenges / solutions / impact / outcomes / details / technologyStack`），页面上「按公司阶段分组」依赖 `startTime` 的字符串比较（`'2025.09'` 这类格式），格式写错项目会掉到最后一组。

`portfolio.vue` 用的是自己 `data` 里的 `currentLang`，只驱动 `getProjectLists()`；页面 chrome 文案才走 `$t()`。所以 portfolio 切语言不会改 VueI18n 的 locale，两套状态是分开的。

`src/i18n/locales/zh-CN.js`、`en-US.js` 只管界面文案，新增 key 必须两边同时加（`fallbackLocale: 'zh-CN'`）。当前语言存 `localStorage.language`，`src/i18n/index.js` 启动时读取。

### 4. 存在大量与线上页面无关的遗留代码

以下目录/文件是从 vol-vue 后台脚手架整包带过来的，当前静态站没有引用，但**不要顺手删**：

- `src/components/basic/*`、`src/components/kindeditor`、`src/components/Community`、`src/components/test.vue`、`src/components/HelloWorld.vue`
- `src/extension/**`
- `src/api/http.js`、`src/api/permission.js`（`main.js` 仍然挂到 `Vue.prototype`，指向的是早已下线的 `119.23.147.44:8034` 后端）
- `src/config/demo.js`、`indexnew.js`、`indexnews.js`
- `html/`（博客草稿）、`2025.md`（年度总结素材）、`上下文.json`（历史对话记录）

要清理先确认，按仓库约定改动前先说明影响面。

## 两个容易踩的坑

1. **路径大小写**：`personregion.vue` 里写的是 `@/Views/PersonProfile/left.vue`，但目录实际是 `src/views`。Windows 下能跑，Linux 构建（CI、Docker）会挂。新增 import 一律用 `@/views/...` 小写。
2. **i18n 硬编码**：`left.vue`、`personright.vue` 已完成 i18n 化（见 `I18N_FIXES_SUMMARY.md`），但 `portfolio.vue` 的 `computed` 里有大量 `isZh ? '中文' : 'English'` 三元表达式。改文案时两处都要对齐，不要只改一边。

## 提交约定

提交说明写清三件事：做了什么、怎么验证（例如 `npm run build` 通过 + 本地 `npm run dev` 打开首页看效果）、出问题怎么回滚（`git revert <sha>`，dist 回滚需重新 build 后提交）。
