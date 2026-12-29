# Zalo中文增强模块 v3.0.40

- 版本号：`3.0.40`（`versionCode: 73`）
- 适配宿主：Zalo `26.12.02.r1`（`261202911`）

## 更新内容

### 1. 撤回消息显示修复与本地持久层防撤回
- **修正撤回键匹配**：Zalo 撤回消息为原地更新（`MsgType=36`、`MsgContent` 清空、`CliMsgId` 保持不变），现改为精确使用自身 `threadId|cliMsgId`。
- **新增本地 SQLite 持久层防撤回**（纯本地、不改任何网络请求、不影响账号安全）：拦截 `SQLiteDatabase.updateWithOnConflict` / `insertWithOnConflict` / `execSQL` 中对 `ChatContent` 表 `MsgType=36` 的写入，写入前保留原 `MsgContent` 并镜像存档至 `archive.db`。
- **适配 `26.12.02.r1` 混淆类**：使用 `getDeclaredConstructors()` 正确 Hook `j84` 构造函数与静态工厂 `d0,s5`；布局上下文动态解析为 `w64`；修复 `j84.u3` 强转异常。
- **Android 14 身份共享 IPC**：`REQ_RESTORE` 与 `ARCHIVE_MSG` 改用 `SecureConfigIpc` 携带发送方身份（有序广播直接回传原文），加 60s 未命中冷却、请求去重与 `WeakReference<View>`。
- **配色与配置同步**：浅色 `#B45309` / 深色 `#FFD166`；`ConfigReceiver` 补齐 `recallOriginal`；`selfCheck` 仅扫描纯数字会话库。

### 2. 翻译与讯飞桥接增强
- 重构为分层单 DEX 架构（`com.translationcore` + `com.translationandroid` + `com.zalocn.controller`）。
- 讯飞本地桥接（`127.0.0.1:18765`）新增弱网自适应回退、TCP 长连接池与设置页健康状态展示；移除失效的广播回退死代码。
