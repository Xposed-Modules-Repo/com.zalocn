# Zalo中文增强模块（com.zalocn）· 分发镜像

> 本仓库供 LSPosed / Vector 模块列表收录与 APK 下载。**源码、更新日志、问题反馈都在主仓库 [guoxpeng/zalo-cn](https://github.com/guoxpeng/zalo-cn)。**

**当前版本：v3.0.45**（完整变更见 [RELEASE_NOTES_v3.0.45.md](RELEASE_NOTES_v3.0.45.md)）

## 这个版本

- **本地 SQLite 持久层防撤回（适配 Zalo `26.12.02.r1`）**：纯本地拦截 `ChatContent` 撤回清空操作，单条撤回原地保留原文并同步 `archive.db`，不改网络包、不影响账号安全。
- **讯飞桥接防弹窗与严格门控**：ACK 超时放宽至 `1200ms`，超时不再拉起讯飞前台；新增 `ensureHostIfSelected`，仅在明确选中讯飞翻译且连接被拒时唤起一次宿主，其他 API 绝不打开讯飞翻译。
- **全面触发式省电改造**：移除 `MessageHook` 600ms 永久轮询与冷启动全库 `selfCheck`（不再启动时扫描 65 个会话库）；配置缓存提升至 `30s`。
- **主线程 0 磁盘 I/O 与内存优化**：消息归档移至单线程 daemon `ARCHIVE_POOL`，清理 `RecallOriginal` 冗余缓存并将 `ROW_SEQ` 改为 `WeakHashMap`。

详见主仓库 [RELEASE_NOTES_v3.0.45.md](https://github.com/guoxpeng/zalo-cn/blob/main/RELEASE_NOTES_v3.0.45.md)。配套桥接模块：`com.eta.iflytekapi 1.0.15`。

## 功能一览

- **界面汉化**：12697 条离线词表，设置/聊天/群组/通知/我的文档全覆盖。
- **消息翻译**：收到的消息自动翻译，原文在上、译文在下独立双行；11 种目标语言可选。点任意消息可强制重翻。
- **输入框「译」按钮**：中文翻成选定语言后填回输入框，检查后再发送。
- **撤回消息显示原文**：还原被撤回内容，淡黄色区分（v3.0.40 升级为本地持久层防撤回）。
- **消息存档**：到达即捕获，本地保存（v3.0.40 升级为本地持久层防撤回）。
- **翻译引擎**：内置免费引擎（Google/Bing/MyMemory）、讯飞本地桥接（`127.0.0.1:18765`），也支持自定义 OpenAI 兼容大模型 API。

## 下载

- 正式版：[主仓库 Releases](https://github.com/guoxpeng/zalo-cn/releases)
- 每次源码 push 后，本仓库 Actions 也会自动构建同名 APK 产物（Actions 页面下载）。

## 安装

覆盖安装即可（与主仓库同签名，无需卸载）。装后 LSPosed / Vector 启用模块并勾选 Zalo 作用域，强制停止 Zalo 再重开。

> 「消息存档」的通知监听通道需要手动开启「设置 → 通知访问 → Zalo中文增强模块」；未开启时由渲染捕获兜底。

## 自动构建

本仓库 `.github/workflows/build.yml` 与主仓库一致：每次 push 到 main 自动构建签名 APK 并上传产物；签名 secrets 已配置，产物与主仓库签名一致，可直接互相覆盖。

构建后会对产物做完整性校验：dex 里若混进 Xposed API 类定义（Vector 会拒载整个模块）或关键组件缺失，构建直接失败，不会产出残缺 APK。

## 协议

MIT。
