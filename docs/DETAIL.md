# 技能管理器 / Skill manager

在 DSH 左侧栏新增「技能」入口，打开一个管理面板，用于维护已安装的 skill。

功能：

- 列出所有已安装的 skill，来源覆盖磁盘根目录（项目 `.dsh/skills`、`.agents/skills`，用户 DSH/agents `skills`，自定义目录，含目录联接/符号链接）以及 DSH 内置的 bundled/运行时 skill，显示名称、描述、来源与启用状态。顶部可按名称/描述/来源筛选，可按名称/来源/状态/大小排序，并显示总数、可见、隐藏计数。
- 查看某个 skill 的 `SKILL.md` 正文与 frontmatter、正文大小，并可一键复制其绝对路径、以新名称复制一份、或「导出给 WorkBuddy」——把整个技能目录打成一个 ZIP（`SKILL.md` 在压缩包根部，配套资源并列，frontmatter 自动补齐 `name`/`description`），可直接导入 WorkBuddy 或其他 agent。
- 批量导出（备份用）：表格每行可勾选，表头全选当前列表；点「导出所选 (N)」把多个 skill 打包成一个 ZIP 下载，每个 skill 保留完整目录（`SKILL.md` 及 `references/`、`themes/`、`scripts/`、`assets/` 等配套文件，二进制按原字节保存）。ZIP 由 Host 以 STORE 模式生成，无第三方依赖。注意多 skill 大包不能直接被 WorkBuddy 导入（它一次只导入一个、且要求 `SKILL.md` 在包根部），导入请用单个 skill 的「导出给 WorkBuddy」。
- 通过切换 frontmatter 中 DSH 原生的 `disable-model-invocation` 字段控制 skill 对模型的可见性（不影响原始指令正文，且不会破坏其它复杂 YAML 字段）。
- 在用户技能根目录新建 skill（目录式 `<name>/SKILL.md`），或删除已有 skill。
- 安装时声明 **「制作 skill」预设模式**（`preset-make-skill`）：新建会话可选，以「skill 创作者」人设启动，挂载文件读写、文件搜索、skill 文件系统与 skill 加载工具，专门用于创建、编辑和维护 skill。
- 在对话里 `@` 指定 skill：向输入框注册一个 `@` 候选项源，`@` 后先出现一个 **「技能」大类**，按 Tab 或点箭头进入后原位展开全部对模型可见的 skill，带面包屑与实时筛选；直接接着输名字（如 `@pdf`）也能就地补全。选中后插入 `/skillName `，由 DSH 原生 skill 工具在发送时注入完整正文（带 60 秒本地缓存）。
- 在「+」菜单里选 skill：注册 `/skills` 命令贡献，输入框旁的「+」菜单中多出「选择一个技能」，打开带模糊搜索的二级选择器，选中后把 `/skillName ` 插入当前草稿（已有内容则追加）。
- 在右侧栏 / 变更审查里安装 skill：右侧栏预览一个 `SKILL.md`，或在「变更审查」diff 面板里看到 agent 刚生成的 `SKILL.md` 时，标题栏出现「安装为 skill」按钮，点一下把这个 `SKILL.md` 连同整个目录安装到用户级 `~/.dsh/skills`，所有 agent 和项目立即可用，无需重启。安装自动规范化 frontmatter 的 `name`、补齐 `description`，同名已存在则拒绝覆盖；非 `SKILL.md` 不显示该按钮。
- GitHub 搜索新建：点顶部「从 GitHub 搜索」，按关键词搜索公开仓库（结果缓存 5 分钟）。每条结果有三个操作：**在 GitHub 打开**（在系统浏览器或右侧栏打开仓库原网页）、**直接安装**（把仓库里的 skill 连同整个技能目录下载到可写技能目录——含 `references/`、`themes/`、`scripts/` 等配套资源，二进制文件按字节保存，无需浏览器或新会话）、**采用**（跳转到「制作 skill」预设模式的新会话，并把仓库信息作为调研上下文预填）；也可直接用关键词进入制作模式。安装前可选目标根目录，默认用户级 `~/.dsh/skills`，对所有 agent 与项目可见；安装后报告文件数并标出正文引用但缺失的资源。还提供**从链接安装**：粘贴 GitHub 仓库/目录/`SKILL.md` 页面地址，直接安装其中指定的那一个 skill（目录或文件链接只装对应 skill，仓库链接装全部，分支从链接读取）。
- 提示词增强：跳转前会尝试用本机已配置的模型（`ctx.llm` 第一个可用 provider/model）把草稿指令改写得更具体；若没有可用模型、余额不足、超时或报错，则保留原提示词并照常跳转。

兼容性：

- 所有服务访问使用软获取与 try/catch，缺少某个槽位或服务时优雅降级，不影响其他插件。「+」菜单的 `/skills` 贡献通过 `ctx.inject(['commandUi'])` 注册，等待依赖就绪，加载顺序不会导致静默丢失。
- 使用宿主主题变量与 React 模块表，不打包任何 DSH Client 内部包。
- 管理 API 由本插件自己的 `webServer` 前缀路由提供，不依赖 Typert 代码生成或跨包 Remote。
- 该路由在处理请求前调用 `connection.requestRejection(request)` 接入宿主准入检查（宿主/Origin 校验 + 已认证 Peer）；没有 `connection` 服务的旧宿主自动跳过，保持兼容。浏览器面板的同源请求携带已签名 Cookie，正常放行。
- 全局扩展点使用带 `skill-forge` 前缀的唯一名（prompt section `skill-forge:use-skills`、`@` 源 `skill-forge`、`/` 命令贡献 `skill-forge-skills`、HTTP 路由 `/dsh-skill-forge-api`），并用 `ctx.effect` 持有 disposer，卸载即可撤销，避免与其他插件重名冲突。
- v1.10.0 加固：frontmatter 块标量与嵌套键改写不再损坏 YAML；自生成 YAML 值统一加引号防类型漂移；复制 skill 克隆整个资源目录；批量导出跟随 junction/符号链接并有循环检测与大小上限；网络请求有重定向上限与超时，请求体按 Buffer 累积避免中文截断；详情导出使用含 frontmatter 的原文。
- v1.11.0 右侧栏入口：在 `sidebar.right.tab.document.actions`（owner 直接给绝对路径）与 `deliverables.review.file.actions`（变更审查，owner 只给 actionUrl，经 `changes.summary` 路由与会话 cwd 解析路径）两个宿主 slot 注入安装按钮；各注册独立、用 `ctx.effect` 管理生命周期，宿主无对应 slot 时静默降级。
- v1.12.0 WorkBuddy 导入兼容：新增 `exportSkillZip`，单 skill 导出时 `SKILL.md` 置于 ZIP 根部、资源并列、frontmatter 补齐 `name`/`description`，符合 WorkBuddy 的 `locateSkillRoot`（根部有 `SKILL.md` 或只包一层目录）。批量导出 `exportBundle` 保留为备份用途，文档标明其不可直接导入 WorkBuddy。
- v1.13.0 DSH 0.3.0 兼容核对：按 0.3.0 源码复核预设包（persona/tool-fs/tool-fs-search/skill-filesystem/tool-skill/tool-todo/tool-ask-user/compaction-basic/command-compact）、`agent-preset` 配置与注册、bundle patch 的 `insert`/`!!js`、`dsh.client` 声明、`window.__ModuleLoader__`、客户端 `commandUi`/`inputTriggers`/`slots`/`uiWorkspace`/`conversation`/`sidebar.panellist`/`layout.main` 及 `systemPrompt.section`，均未变化；0.2.3-alpha.2 新增的 `useTheme`/`useMediaQuery`/`useMobile` 标准 prop 由框架注入，本插件不手搓 slot props，list slot 的 `[data-slot-item]` 包裹层不影响 `.skm-*` 类名样式。`engines.dsh` 保持不声明。
- v1.13.1 主按钮文字不可见修复：`.skm-btn.primary`（含模态框内覆盖规则）不再把 `--dsw-alias-bg-base` 当文字色（`dsh-video-skin` 等皮肤用 `!important` 把它覆盖为半透明 `rgba()`），改为官方组合 `--dsw-alias-button-primary-fill` + `--dsw-alias-label-primary-foreground`，悬停 `--dsw-alias-button-primary-hover`，并保留 `brand-primary` / `label-primary-inverted` / `bg-base` 旧令牌兜底。

限制：在面板中以只读方式预览 skill 正文；编辑正文请使用你熟悉的文件工具直接修改 `SKILL.md`，面板会自动反映改动。
