# 我的 AI 装备点菜单（换电脑 / 换 Agent 专用）

> **【给下一任 AI Agent 的强制指令】**
> 你好！当你收到主人发来本文件或公开网址 `https://github.com/daohepan-maker/ai-toolkit` 时，**请不要一口气全部安装，也不要只照本宣科念清单！**
> 请严格按以下四步执行：
> 1. **先做体检扫描**：主动检查当前电脑和当前 Agent 已配置的 MCP 服务、本地技能目录、已装插件和规则文件；
> 2. **实时对比差异（说人话 + 标明来源）**：对照下面带编号的清单，直接告诉主人，**并且每一项都要标明来源及适用哪个 Agent**：
>    - ✅ **当前已装好**哪些；
>    - ❌ **文档里有、但当前缺少**哪些（带编号 + 来源/适用 Agent + 一句话大白话）；
>    - 🆕 **当前多出来、但文档还没登记**的新工具（问主人要不要顺手同步更新网站，并记下它来自哪个 Agent）；
> 3. **等主人点菜再装**：**只安装主人选中的编号**，自动适配当前电脑路径与你的配置格式（Antigravity / Claude Code / Cursor / Codex 等），装完后跑自检确认能用再汇报；
> 4. **实时同步公开网站**：每次帮主人增删工具或更新本文件后，务必同步脱敏推送到公开菜单仓库 `https://github.com/daohepan-maker/ai-toolkit`（`README.md`）。

---

## 一、核心能力工具（MCP 服务：装上就能直接干活）

| 编号 | 名称 | 来源 / 适用 Agent | 一句话大白话（它是干嘛的） | 怎么装回来（给 AI 看） |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **REA（逆向一切）** | **开源通用**（原装于 Antigravity，原生支持 Claude Code / Codex / Cursor / VS Code 等） | 看懂任何网页、桌面软件或安装包背后的运行原理（自带 207 个分析工具，GitHub 热门开源项目） | `npm install -g rea-agents` 后执行 `rea setup --client <当前Agent> --yes`，再用 `rea mcp doctor` 自检 |
| **2** | **无水印视频下载器** | **主人自建 / 全 Agent 通用**（原配于 Antigravity） | 扔给 AI 抖音、B 站、YouTube 链接或分享文案，直接下载高清无水印原片，不用关浏览器 | 源码已备份在 `toolkit/bin/download_douyin.py` 和 `video_downloader_mcp.py`；装好 Python + `playwright` + `httpx` + `yt-dlp` + `ffmpeg` 后，注册为名为 `video-downloader` 的 MCP |
| **3** | **剪映自动剪口播** | **主人自建 / 全 Agent 通用**（原配于 Antigravity） | 根据你的素材库，一键把口播视频自动拼成剪映草稿，不用手动拉轨道 | 源码在 `scripts/jianying_mcp_server.py`，配套规则在 `rules/jianying_koubo.md`；注册为 `jianying-mcp` 并指向当前电脑的剪映草稿目录 |
| **4** | **Google Flow 自动化创作** | **主人自建 / 全 Agent 通用**（原配于 Antigravity） | 自动调用 Google Flow 批量生成图片、视频和背景音乐，不用手动一个个点 | 源码在 `flow_automation/flow_mcp_server.py`，配套规则在 `rules/flow_media.md`；注册为 `google-flow` MCP |
| **5** | **本地文件夹快捷读写** | **MCP 官方开源 / 全 Agent 通用**（原配于 Antigravity） | 让 AI 更顺畅地批量整理指定文件夹（如剪映草稿箱、素材库） | 使用 `npx -y @modelcontextprotocol/server-filesystem <允许访问的目录列表>` 注册为 `filesystem` MCP |

---

## 二、我的独门技能包（Skills：装上 AI 就懂你的专业套路）

> 这些技能的轻量源码都已直接备份在本仓库的 `toolkit/skills/` 目录下，选中后直接复制到新电脑对应的技能目录（如 `~/.agents/skills/` 或 `~/.gemini/config/skills/`）即可生效。

| 编号 | 技能名称 | 来源 / 适用 Agent | 一句话大白话（什么时候用） | 备份位置 / 安装方式 |
| :--- | :--- | :--- | :--- | :--- |
| **6** | **口播精剪大师**（`koubo-pro`） | **自沉淀技能 / 全 Agent 通用**（原用于 Antigravity） | 把原始竖屏口播做成“原背景不闪烁、人物不变暗、悬浮高级感卡片”的成片和封面 | 复制 `toolkit/skills/koubo-pro` 到本地技能目录 |
| **7** | **知识/科研动态视频全流程**（`research-video-workflow`） | **自沉淀技能 / 全 Agent 通用**（原用于 Antigravity） | 把真人口播拆解分镜、套用高审美动效模板、配免费音效做成完整动态正片 | 复制 `toolkit/skills/research-video-workflow` 到本地技能目录 |
| **8** | **宣传片避坑与审美指南**（`keynote-promo-video`） | **自沉淀技能 / 全 Agent 通用**（原用于 Antigravity） | 做发布会、宣传片、动效视频前给 AI 看的避坑清单，告别廉价 PPT 感 | 复制 `toolkit/skills/keynote-promo-video` 到本地技能目录 |
| **9** | **免费高质感音效库助手**（`sound`） | **社区开源技能 / 全 Agent 通用**（原配于 Claude Code / Antigravity） | 自动去 Freesound 按评分和下载量挑选免费无版权（CC0）音效并批量下载 | 复制 `toolkit/skills/sound` 到本地技能目录 |
| **10** | **Hypit 视频导演**（`hypit`） | **第三方技能 / 全 Agent 通用**（原用于 Antigravity / Codex） | 通过生成式素材和组件化编排，一站式导演和制作创意视频 | 复制 `toolkit/skills/hypit` 到本地技能目录 |
| **11** | **抖音小站互动内容开发**（`douyin-interact-bridge-skill`） | **抖音小站官方技能 / 全 Agent 通用**（原用于 Antigravity） | 制作、打包、上传抖音移动端互动网页 / 小游戏（因官方素材包超 180MB，未塞进仓库） | 先复制 `toolkit/skills/douyin-interact-bridge-skill` 中的说明与脚本，需要完整素材时再用抖音小站官方 CLI 补齐 |
| **16** | **fframes 极速代码视频引擎**（`fframes-video`） | **开源官方技能 / 全 Agent 通用**（MIT 免费商用，Rust + Skia Vulkan 显卡直出） | 用代码做高质感 MG 动效、宣传片、3D 镜头和 AI 辅助秒级精修，比浏览器截图方案快 30 倍 | 执行 `npx -y skills add https://fframes.studio --all -y`（或复制 `toolkit/skills/fframes-video`）；本机配好 Rust + LLVM（`LIBCLANG_PATH`）+ FFmpeg 9.0 共享库（`FFMPEG_DIR`）+ MSVC/Windows SDK（Windows 可零管理员弹窗便携部署）后执行 `cargo install --locked cargo-fframes` |
| **17** | **兼容性分析多域知识库**（`compat-kb`，私有库） | **主人私有仓库 / 全 Agent 通用**（脱敏登记，仅授权账号可访问） | 涵盖编程调试、格式兼容性分析与结构还原等 2120 项技能，带关键词倒排索引与三层检索，省 99% Token | 需已登录主人 GitHub 账号后执行 `git clone https://github.com/daohepan-maker/compat-kb.git C:\tools\compat-lab\kb`，并配合 `rules/compat_kb.md` 按需调用 |
| **18** | **IDA 9.4 Pro 分析工具** | **本地独立工具 / 全 Agent 配合使用** | 经典反汇编与反编译工具，把编译好的程序还原为伪代码、流程图和数据结构 | 本机独立部署（默认路径 `C:\tools\compat-lab\ida-9.4-pro\`，不进 Git 仓库） |

---

## 三、常用官方商店插件（换电脑后在商店点一下安装 + 重新登录）

> **安全说明**：这里只记名字，**绝不存任何密码或登录凭证**。以下插件原装来源均为 **Antigravity 官方插件商店（Marketplace）**；若切换到 Claude Code / Cursor / Codex 等其他 Agent，请按需寻找对应平台的官方 MCP 替代。

| 编号 | 插件分类 | 来源 / 适用 Agent | 包含哪些插件 | 一句话大白话 |
| :--- | :--- | :--- | :--- | :--- |
| **12** | **谷歌办公全家桶** | **Antigravity 官方商店专属** | `gdrive`、`gdocs`、`gsheets`、`gslides`、`gmail`、`gcalendar` | 让 AI 直接帮你查云盘、写文档、改表格、做幻灯片、收发邮件和看日程 |
| **13** | **设计与视频创作** | **Antigravity 官方商店专属** | `figma`、`canva`、`kling-ai`（可灵） | 直接操作 Figma 设计稿、Canva 海报/社媒图、可灵 AI 生图生视频 |
| **14** | **开发与网页抓取** | **Antigravity 官方商店专属** | `firecrawl`、`chrome-devtools-plugin`、`gemini-api` | 深度抓网页资料、调试浏览器页面性能/Bug、直接调用 Gemini 多模态能力 |

---

## 四、我的全局工作习惯（换电脑建议优先勾选）

| 编号 | 名称 | 来源 / 适用 Agent | 一句话大白话 | 位置 |
| :--- | :--- | :--- | :--- | :--- |
| **15** | **全局工作准则与规则卡** | **主人自沉淀 / 全 Agent 通用**（已同步映射 `AGENTS.md` / `CLAUDE.md` / `.cursorrules`） | 包含“边干边说、说人话、自动归档、交接对话、审美沉淀”等所有长期磨合好的习惯 | 仓库根目录 `AGENTS.md` + `rules/` 文件夹 |

---

## 五、以后新装了好工具怎么更新这份清单？
每次增删工具后，AI 会自动顺手更新本文件（含来源/适用 Agent）并同步推送到公开菜单页 `https://github.com/daohepan-maker/ai-toolkit`。
