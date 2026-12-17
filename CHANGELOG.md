# 更新记录

## 未发布

- **兼容 DSH 0.3.0-rc.3**：`engines.dsh` 从 `>=0.2.0-rc.1 <0.3.0-0` 放宽到 `>=0.2.0-rc.1 <0.4.0-0`（旧上限把 0.3 的 bundle 直接判为 incompatible-version 而整包跳过）。
- 面板测量祖先节点时把向上查找上限从 4 层提到 12 层，适配 0.3 新增的 `[data-slot-item]` / `[data-slot-children]` 包装层（display:contents，无布局盒，会被跳过）。
- **认证适配 0.3**：0.3 移除了 `connection.requestRejection`，改为 WebServer 路由准入（`auth: 'required'`）并把 Peer 作为第三个参数传给 handler。路由声明 `auth: 'required'`；handler 收到 Peer 时直接放行（认证已由宿主完成），旧宿主仍回落到 `requestRejection`。

## 1.1.3

发布于 2026-12-13。

- **面板改为 portal + fixed 定位**：宿主把 composer 放在 `overflow:auto` 的滚动容器里，原先 `position:absolute` 的面板一旦高过卡片上方余量，头部与模式标签会被整条裁掉（0.2.2-rc.5 实测面板 top 到 -66）。现在面板经 `ReactDOM.createPortal` 挂到 `document.body`，按测量到的卡片位置摆位，`max-height` 取卡片上方可用高度，窗口变矮或草稿变高都不会再被切。
- 面板位置在 `resize`、捕获阶段 `scroll` 与卡片尺寸变化（`ResizeObserver`）时重算；槽位里只保留一个 0 高的测量锚点。
- `test/client.test.mjs` 补 `react-dom` 的 `createPortal` 桩。
- **迭代模式加常用指令**：输入框下方一行 chip（再短一点 / 说得更具体 / 加「不做」清单 / 补输出格式 / 语气更直接），点一下追加到指令里而不是替换，光标留在末尾；中英双语。
- 同一句 chip 重复点击不再叠加（按「；」切分逐段比对，已存在就不追加）。
- 修 `instruction` 未订阅导致 chip 点击只改 state 不改输入框的问题（输入框改为受控于 store）。

## 1.1.2

- **面板头部**：关闭按钮固定在右侧。窗口变窄时不再把语言选择与 × 挤到第二行；面板窄于 420px 时收起「默认模型 · …」标识，宽度让给标题。标题与模型名改为省略号截断。
- **模式标签**：改用 `inline-flex` 保证文字垂直居中，圆角写死 12px（等于 24px 高度的一半），不再依赖浏览器按钮的默认样式。
- **快捷键图标按平台显示**：替换按钮在 macOS 上显示 `⌘↵`，Windows / Linux 上显示 `Ctrl+↵`；回车胶囊由描边改为底色，亮暗主题下都与按钮保持一档对比。触发逻辑本来就是 `metaKey || ctrlKey`，两个平台都能用。
- 两份 README 补上 Ctrl+↵ / Ctrl+Z 的说明；徽章去掉 tag、换成 `dsh-plugin` 标识。

## 1.1.1

- 补充 npm 检索用的 `keywords`（`dsh-client`、`prompt-optimizer`、`composer` 等），不改动运行时行为。
- 新增仓库根 `screenshots.json`，供插件市场卡片读取截图；该文件不进入 npm 包。
- 修正英文 README 的许可证徽章缓存参数，与中文版一致。

## 1.1.0

- **许可证改为 MIT**（1.0.x 期间为 AGPL-3.0）。四种模式的模板骨架与文案重写为原创实现，不再沿用上游 `prompt-optimizer` 的模板表达；`LICENSE` 换成 MIT 全文，`package.json` 的 `license` 字段同步。
- 结构化模式改用 `# 角色 / ## 适用场景 / ## 能力范围 / ## 工作约束 / ## 执行流程 / ## 开场方式`；分析式改用 `# 任务目标 / ## 前提与输入 / ## 分析维度 / ## 判定标准 / ## 执行顺序 / ## 输出格式 / ## 交付前自检`。
- README 两份的「模式」表与「许可与致谢」同步；安装方式拆成 Desktop / web-CLI / 离线包与源码三小节。

## 1.0.5

文档版：顶图与下方「界面示意」提示语并为同一段，去掉两者之间的段落间距。无行为变更。

## 1.0.4

文档版：中英双语 README（`README.en.md`）、标题下的语言入口与徽章排布、顶图改为亮色示例并垂直居中；去掉与 h1 底边框重复的分隔线。无行为变更。

## 1.0.3

文档版：README 换成亮色示例图并重排图文（顶图 → 上手 → 失败态），验证记录从 README 拆到 `docs/verification.md`，README 只保留结论。无行为变更。

## 1.0.2 — 2026-11-12

- 打开面板时先按 `/meta` 的 `limits.maxChars` 就地拦下超长草稿（原来只有 Host 侧 413 兜底）。
- 文档修正：安装/回滚命令、升级后的刷新方式（需硬刷新）、失败表里的超长说明、单测数量；移除已失效的 `private: true` 说明。
- `package.json` 补 `author`；仓库里误提交的 `*.bak-rename` 备份删除并加入 `.gitignore`。

## 1.0.1 — 2026-11-12

- 包名统一为 `@infcel/dsh-prompt-optimizer`（源码、patch、client 模块 id、本机 profile 依赖全部对齐），发布不再依赖打包期改写。
- 补 `repository` / `homepage` / `bugs`，npm 页面可跳回仓库。
- 无功能变更，无行为变更。

## 1.0.0 — 2026-11-12

首个可发布版本，已发布到 npm：`@infcel/dsh-prompt-optimizer@1.0.0`。功能与验证状态见 README 的「验证记录」。

- 输入框右侧 **✦ 优化** 按钮，面板从输入框上方浮出，逐字流式生成（SSE）。
- 五个模式：自动、结构化、分析式、精修、迭代；输出语言可跟随原文 / 简体中文 / English。
- 用当前会话的默认模型（`agentDefaultModel.currentSelection()` 四步回落），不需要另配 API Key；模型缺失时面板直接进降级态，不发请求。
- 回填是一次可撤销编辑，⌘Z 一步还原；生成期间草稿变动会拦下并要你显式覆盖。
- `{{变量}}` 逐字保留并在生成后核对缺失；含 `@` 引用时按整段优化并给出横幅提示。
- 中英双语界面，跟随 Harness 语言设置即时切换。
- 移植自 [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer) 的四个模板，按 AGPL-3.0-or-later 发布。
