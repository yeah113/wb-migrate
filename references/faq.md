# wb-migrate 故障速查（按错误码索引）

> 所有失败输出首行形如 `[E-XXX] 说明`。先按码查表，一条命令定位，不必读完日志。
> 码值含义是接口契约：只增补提示，不改含义、不复用旧码。

## 按错误码速查

| 错误码 | 典型症状 | 根因 | 一条命令解法 |
|--------|----------|------|--------------|
| `E-LOCK` | `database is locked`、合并到一半停下 | WorkBuddy 客户端未退出，或定时任务正在写库 | 完全退出 WorkBuddy（含托盘图标）→ 确认无自动化在跑 → 重跑同一条命令（幂等） |
| `E-PERM` | `Permission denied`、退出码 3 | 目标目录无写权限 / 被杀软锁定 / Windows 只读属性 | 关闭客户端重试；Windows 用管理员终端；或换 `-o` 到可写目录 |
| `E-SANDBOX` | 命令"成功"但文件没变、配置没落盘、写后读回为空 | 沙箱「剥写」策略拦截了核心配置写入 | 关闭 WorkBuddy 沙箱或切「完全放开」模式后重跑（幂等，不会写脏） |
| `E-NOTFOUND` | `备份包不存在`、`数据目录不存在` | 路径拼错 / 包被移动 / 源目录不是 `~/.workbuddy` | `--wb-home` 指定真实目录；`info <pkg>` 确认包路径；`scan` 确认源 |
| `E-BADPKG` | `BadGzipFile`、`Compressed file ended before...` | 传输中断、下载不完整、U 盘拷贝被截断 | 重新导出/重传；比对源/目标文件大小；`verify <pkg>` 复核 |
| `E-CHECKSUM` | `校验失败, 拒绝恢复 (N 个错误)`、退出码 2 | 包被改动，或写入时中断导致清单与实际不符 | 重新导出；若只是单文件坏了，`info <pkg> --verify` 定位后再决定是否用 `--allow-unknown` 放行 |
| `E-JSON` | `Expecting value`、`Expecting ',' delimiter` | 目标端配置被手工改坏，或备份包内 JSON 损坏 | 用备份包里的同名文件覆盖；或从 `<name>.bak-<时间戳>` 恢复 |
| `E-DB` | `no such table`、`database disk image is malformed` | 目标库缺表（App 版本更旧）/ 源库损坏 | 先启动一次 WorkBuddy 让目标端建表；仍失败用 `--create-missing-tables`；源库损坏见下「DB 索引损坏」 |
| `E-INTERRUPT` | `用户终止`、退出码 4 | Ctrl+C / 关窗口 | 备份：`backup --resume <BACKUP_ID>` 续传；恢复：`rollback --latest` 撤销 |
| `E-UNKNOWN` | 其他异常 | 未归类 | 先 `--dry-run` 预检；再带 `-v` 重跑取堆栈（日志在 `~/.workbuddy/logs/wb-migrate-*.log`） |

## 常见问题（非报错类）

### 恢复后对话在列表里看不到
1. `doctor` 看「对话」项是否 ✓；
2. 检查 `sessions.user_id` 是否被正确映射（恢复时加 `--target-user-id <uuid>` 覆盖自动探测）；
3. 检查 `sessions.cwd` 是否指向目标机存在的目录——`--auto-map` 会按 home 前缀重写，未加则保留源机路径。

### 恢复后技能列表空白
1. `doctor` 看「技能」项数量；
2. 技能目录在 `~/.workbuddy/skills/`，索引在 DB 表 `local_skills`（v3.3 起随 `skills` 模块合并）；
3. 数量为 0 说明包内不含 `skills` 模块：重跑 `restore <pkg> --modules skills`；索引为空则重启一次客户端让其重建。

### 恢复后空间 / 资料库不显示
`spaces` 表随 `shared` 模块合并，`primary_folder_path` 需要 `--auto-map` 才能重写；跨机后若空间根目录不存在，客户端会置为不可用——按提示重建目录后重新 pin 一次即可。

### 恢复后产物列表（会话里的交付文件）指向死路径
`artifact-index/*.json` 的 `uri` 是 URL 编码绝对路径。v3.3 起 `--auto-map` 会做 `unquote → 前缀重写 → quote`；若包是旧版本工具生成的，重跑一次 `restore --auto-map --modules artifacts` 即可修复。

### 助手名字 / 工作区名字变回默认
`assistant-display/`、`user-display/`、`workspace-display-names.json` 属 `config` 模块，v3.3 起默认包含；旧包需补 `--modules config`。

### 自定义指令 / 语气风格没迁过来
`app/app-config.json` 只迁 `personalization` 子树。若目标端已存在同键，默认 `merge` 策略保目标端值，用 `--conflict overwrite` 可让源值覆盖。

### DB 索引损坏
```bash
sqlite3 ~/.workbuddy/workbuddy.db "PRAGMA integrity_check;"
sqlite3 ~/.workbuddy/workbuddy.db "REINDEX;"
```
仍失败：用 `rollback --latest` 回到恢复前，再退出客户端重试。

### Windows 长路径报错
确认 `LongPathsEnabled=1`（`reg query HKLM\SYSTEM\CurrentControlSet\Control\FileSystem /v LongPathsEnabled`）。工具已对超长路径加 `\\?\` 前缀，但系统开关未开时仍可能失败。

### 包体太大传不动
```bash
wb-migrate backup --profile lite -o ~/Desktop          # 不含产物/应用大目录
wb-migrate backup --modules skills,memory,assistant -o ~/Desktop   # 只搬核心
```
`artifacts`（blobs/artifact-index 等）与 `apps`（app/）通常占大头，可后续单传。

## 幂等性说明

`backup` 与 `restore` 都可安全重跑：
- 备份写入 `.part` 再改名，中断不留半成品；`--resume` 从未完成模块继续；
- 恢复按相对路径逐文件判定（merge 跳过已有），DB 走 `INSERT OR IGNORE`；
- 每次恢复前自动快照，`rollback --latest` 按 sha256 校验后倒序撤销。
