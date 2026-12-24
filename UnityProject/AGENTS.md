# Unity 项目指令（ZMFrameWork_HyBridCLR）

本文件补充本 Unity 工程的 AI/自动化协作约束。Qoder 用户级全局技能（unity-cli、unity-pipeline 等）在用户目录维护；仓库内随项目版本化的项目技能与规程以 `.codex/skills/unity-cli/` 和本文件为准。

## 工程事实

- Unity 项目根是本目录（仓库外层 `ZMFrameWork_HyBridCLR/` 下的嵌套 Unity 工程）；外部 CLI 为 `Tools/unity.exe`；Unity 版本以 `ProjectSettings/ProjectVersion.txt` 为准（当前 `6000.6.12f1`）。
- Unity 侧自动化执行基础是内嵌包 `Packages/com.unity.pipeline`（Editor 内 HTTP/JSON 服务 + 命令集）。命令、参数 schema 与包内 `Documentation~/` 是操作依据，不要把其他工程的接口或网上示例当作本项目接口。
- 项目技能文档在 `.codex/skills/unity-cli/`（`SKILL.md` + `references/`）；可选 Python 包装器为 `.codex/scripts/workflow.py`（首次使用 `pip install -r .codex/scripts/requirements.txt`）。包装器只封装包的一部分能力，原生 `Tools/unity.exe` 始终可用。
- 内嵌包 `Packages/com.unity.pipeline` 的 `package.json` 已移除对 UPM `com.unity.nuget.newtonsoft-json` 的依赖，以复用本工程 `Assets/Plugins/Newtonsoft.Json-for-Unity-13.0.102`（jilleJr Newtonsoft 13.0.102，HybridCLR AOT/热更在用）。升级或重新复制该包后需重新应用此移除，否则会出现同名 `Newtonsoft.Json.dll` 重复程序集冲突；不要删除或移动 `Assets/Plugins/Newtonsoft.Json-for-Unity-13.0.102`。
- 本工程是 ZMGCFrameWork / ZMUIFrameWork + HybridCLR 热更项目（`Assets/HotUpdate`、`Assets/Main`、`Assets/Editor`、`Assets/Plugins`），**不是 TEngine**：不存在 `GameModule`、UniTask、`Assets/GameScripts/HotFix`、`Configs/GameConfig`(Luban)、DOTS 模块约定，也没有 `Books/` 目录或外层 `AGENTS.md`。不要套用这些 Rougelike/TEngine 专属路径、命名或技能路由。

## 连接与执行边界

- 命令使用实时发现的 `<group> <name>` 全名（如 `script recompile`、`scene list_open`），参数按 schema 原样传键，不统一替换命名。查询不能凭名称判定；新增对象、截图、切换选择、Profiler、Play Mode、脚本与菜单都可能改变状态。
- 服务可连接与 Editor 空闲是两个条件，状态观察不要求 Editor 空闲。离线或无连接时源码/文档工作可继续，实际 Editor 验证记为 blocked；不自动安装或升级，也不连接本机其他 Unity 工程替代本项目验证。
- 源码修改使用代码编辑工具；`eval`、`script run`、MethodReload、菜单触发与文本写入不能绕过代码审查和 Unity 授权。
- Unity 写入前先展示具体工程、目标、参数、输入与保存范围，取得该范围的明确授权后再执行；删除、覆盖、包/设置、平台切换、真实构建单独确认。`confirm`/`approve` 是命令或审批参数，不等于用户授权。
- 编译、导入、测试与写入串行；已发送的写入若结果未知，先查真实状态，禁止自动重放。`dry-run`、Undo、authoring root 各有适用范围，不代表全工程事务回滚或安全沙箱。
- 缺连接、命令、匹配测试或必需依赖时报告具体阻塞；交付需包含命令与筛选器、目标身份、启动响应与终态、执行数量及产物路径。外层 `success=true` 不能覆盖内层失败；区分结构检查、运行验证、截图观察与人工验收。

## 鉴权与本地产物

- Pipeline 描述文件（`Library/Pipeline/.unity-pipeline-port`、`.unity-pipeline-runtime-port`）含 evalToken/鉴权信息，**禁止读出到日志、提交或分享**。`Library/`、`Temp/`、`Logs/`、`UserSettings/` 为机器/本地产物，不复制、不提交。
- 端口默认在 `127.0.0.1:7800–7849` 自动选取；`UserSettings/` 是用户/机器特定配置，不从其他工程复制。
- 根目录 `HttpServer/hfs.exe` 是独立文件服务器，与 Pipeline 的 `127.0.0.1:78xx` + token 协议无关，不要混淆或覆盖；`AssetBundle/`、`HotAssets/`、`HybridCLRData/` 为构建/热更产物，不要当作源码改动。

## 包装器与 Rougelike 遗留说明

`.codex/scripts/workflow.py` 自 Rougelike 原样复制，核心 unity 子命令（`unity list/describe/query/preview/apply`、`approve`、`report`，以及原生 `Tools/unity.exe`）在本项目可用。以下为 Rougelike/TEngine/Luban 专属内容，本项目无对应命令或文件，调用会 blocked/失败，不要视为可用功能：`luban`、`ui`、`dnf_migrate`、`tengine_bake_ugui`、`verify --profile full`，以及 `check`/`doctor` 中针对 `Books/AI-Development-Workflow.md`、`UnityProject.sln` 的结构断言（本项目无 `Books/`，解决方案由 Unity 生成且名称不是 `UnityProject.sln`）。需要这些检查在本项目干净通过时，再单独裁剪适配 Python 脚本。
