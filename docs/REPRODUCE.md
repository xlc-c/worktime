# WorkTime 复现手册（可直接交给另一个 AI）

> 目标：任何人（或 AI）只看这份文档 + 仓库，就能把同一个东西重新搭出来、跑通测试、发出
> Windows 端与 Android 端产物，并知道哪些坑已经踩过。

---

## 0. 一页速览

| 项 | 值 |
|---|---|
| 仓库 | `xlc-c/worktime`（MIT） |
| 当前 main | `ba7615bc8256775f02327469f6aea94108685f7d` |
| 核心版本 | `wt/__init__.py` → `0.2.1` |
| 技术栈 | Python 3.10+（纯标准库为主）+ SQLite；Android 端 Java（零第三方依赖）+ Gradle |
| 测试 | 68 个 unittest，全绿（`python -m unittest discover -s tests`） |
| 发布 | `v0.2.0`（源码）、`android-v0.1.0`（pre，含 debug APK 22 KB）、`v0.1.0`（旧，Windows ZIP） |
| CI | `.github/workflows/android.yml`：推 `android/**` 自动构建 APK 并挂到 Release |
| 平台 | Windows ✅（完整）；Android ✅（采集端 v0.1）；macOS/鸿蒙 NEXT 规划中 |

一句话：**采集器按平台各写一份，分段/命名/规则/计费/报表/同步只有一份 Python 核心。**

---

## 1. 这个软件是什么

Windows 本机“工作时间线”工具：自动记录前台应用、窗口标题、浏览器页面、焦点输入框文本、
剪贴板复制粘贴，切成一条时间线，可拖拽/打标签/拆分，支持层级事项、自动规则、
可选多端同步、按小时计费的工时单。**数据只存本机，HTTP 只绑 127.0.0.1，无遥测、无上传。**

Android 端是采集器：用系统 `UsageStatsManager` 记录前台应用与时长，手机上看“今天各应用用时”，
导出 `worktime-raw` JSON，回到电脑导入同一套核心生成时间线与报表。

---

## 2. 目录结构与职责

```
worktime/
├─ wt/                        # 共享核心（Python，纯标准库）
│  ├─ cli.py                  # 命令行入口（collect/process/report/simulate/review/
│  │                          #   rules/matter/invoice/sync/import-raw/live/prune/status）
│  ├─ store.py                # SQLite schema + 迁移 + 读写（唯一数据入口）
│  ├─ segment.py              # 原始事件 → 时间段（合并/吸收短切换/URL 切分/剪贴板关联）
│  ├─ classify.py             # 聚类 + 确定性命名 + 本地 LLM 命名（可选）
│  ├─ rules.py                # 自动规则（app/title/domain/focused → 事项，支持 re: 正则）
│  ├─ policy.py               # 采集预设 strict/metadata/standard/full/enterprise
│  ├─ config.py               # 默认配置 + config.json 合并（含 sync 默认关闭）
│  ├─ billing.py              # 事项费率（父级继承）、取整、工时单 Markdown/CSV
│  ├─ report.py               # 日报/周报/月报/年报 + Markdown/CSV/XLSX
│  ├─ sync.py                 # worktime-bundle 导出/导入，逐通道开关，foreign_days 隔离
│  ├─ crypto.py               # ChaCha20 + HMAC-SHA256（scrypt，缺则 PBKDF2 兜底）
│  ├─ importers.py            # worktime-raw 导入（Android/脚本 → 桌面核心）
│  ├─ collector.py            # Windows 采集器（采样循环、心跳、暂停）
│  ├─ winapi.py               # 纯 ctypes 的 Win32 封装（无 pywin32）
│  ├─ uia_focus.py            # UI Automation 读焦点控件文本（跳过 IsPassword/排除程序）
│  ├─ server.py               # 127.0.0.1 接收浏览器扩展的页面事件
│  ├─ review.py               # 本地复核页 HTTP 服务 + JSON API
│  ├─ webui/                  # 复核页前端（index.html / app.js / style.css，零依赖）
│  └─ simulate.py             # 生成模拟数据（测试/演示/截图）
├─ tests/                     # 68 个测试（分段/聚类/规则/同步/计费/隐私/导入/API/策略）
├─ android/                   # Android 采集端（Java，无 AndroidX、无第三方库）
│  └─ app/src/main/java/com/xlc/worktime/
│     ├─ MainActivity.java    # 今日各应用用时 + 暂停/继续 + 导出/分享
│     ├─ CaptureService.java  # 前台服务，每分钟采样一次
│     ├─ UsageCollector.java  # UsageStats 事件 → raw_activity 行
│     ├─ Db.java              # SQLiteOpenHelper，表结构与桌面一致
│     └─ RawExport.java       # 生成 worktime-raw JSON
├─ extension/                 # Chrome/Edge MV3 扩展（页面标题/URL/正文）
├─ scripts/                   # 打包、启动项、托盘（PowerShell）
├─ docs/                      # privacy / RULES / SYNC / BILLING / PLATFORMS / IT 审批材料
└─ .github/workflows/android.yml   # 构建 APK → Release
```

---

## 3. 架构：一份核心，多种采集器

```
Windows 采集器 ─┐
Android 采集器 ─┼─→ 原始事件（SQLite 表 / worktime-raw JSON）
脚本/其他平台  ─┘            │
                             ▼
              共享核心：分段 → 规则/聚类命名 → 计费 → 报表 → 同步
                             │
                             ▼
               复核页（127.0.0.1:18732）· Markdown/CSV/XLSX · .wtb 同步包
```

关键原则：

1. **采集器只记“何时、哪个应用、什么标题”**，不做任何统计口径。
2. 所有统计都在 `wt/segment.py` + `wt/report.py`，保证 Windows/Android 数字一致。
3. 跨设备/跨平台的数据交换统一走两种包：`.wtb`（时间线，给另一台电脑看报表）和
   `worktime-raw`（原始事件，给桌面核心重新分段）。

---

## 4. 核心能力与实现要点

| 能力 | 实现位置 | 要点 |
|---|---|---|
| 自动分段 | `segment.py` | 相邻同样 app+title 合并；短切换吸收；浏览器 URL 变化切段；复制→粘贴配对做“同一任务”关联 |
| 自动命名 | `classify.py` | TF-IDF + 平均连接聚类；确定性命名（取最长标题/ID 正则）；可选本地 llama.cpp 模型 |
| 自动规则 | `rules.py` | 条件 `app/title/url_domain/focused` 全 AND；支持 `re:` 正则与 `=` 精确；优先级排序，先命中先赢；人工标签永远覆盖规则 |
| 手动复核 | `review.py` + `webui/` | 拖块移动/改时长/拖到事项打标签；详细抽屉；段内拆分；打断识别 ⚡ |
| 计费 | `billing.py` | 事项路径 `客户 / 项目 / 子任务`，父级费率继承；`round_minutes` 取整；`wt invoice` 出工时单 |
| 多端同步 | `sync.py` | **默认关闭**；逐通道勾选（times/matters/window_titles/urls/page_text/focused_text/clipboard）；写用户指定文件夹；导入进 `foreign_days` 隔离；按 (device,date) 幂等 |
| 加密 | `crypto.py` | `WTB1` 信封：KDF id + salt + nonce + ChaCha20 密文 + HMAC-SHA256；scrypt 不可用时 PBKDF2 12 万轮 |
| 隐私 | `policy.py`/`collector.py`/`uia_focus.py` | 5 档预设；密码框（IsPassword）与排除程序不读；私钥/JWT/AWS Key/卡号(Luhn)/身份证跳过；高熵串只存哈希+长度 |
| 实时状态 | `store.py` meta + `review.py` `/api/live` | 采集器写心跳；复核页状态胶囊 + 暂停按钮；托盘脚本 `scripts/worktime-tray.ps1` |
| 原始事件导入 | `importers.py` | 校验 `worktime-raw` v1；按天导入，默认先清空该天（`--keep` 追加） |

---

## 5. 数据契约

### 5.1 SQLite（`wt/store.py` 是唯一权威）

```sql
raw_activity(id, ts, app, proc, title, pid, idle_sec, screen)   -- 采集的原始事件
web_events(id, ts, browser, url, page_title, visible_text, selection, incognito)
clipboard_events(id, ts, text_hash, preview, app, title, chars)
focus_events(id, ts, app, title, text_preview)
segments(id, date, start_ts, end_ts, duration_s, kind, app, title, url, page_title,
         page_text, focused_text, clipboard_text, link_id, auto_task, auto_matter,
         confidence, final_task, final_matter, evidence, rule_name)
aliases(id, kind, pattern, task, matter, created_ts)
rules(id, name, enabled, priority, app, title, url_domain, focused, task, matter,
      matches, last_hit_ts, created_ts)
matters(id, path, rate, currency, billable, note, created_ts)
meta(key, value)                      -- 心跳/暂停/设备 id
foreign_days(device_id, device_name, date, segments_json, ...)   -- 同步导入隔离区
sync_files(sha, path, source, imported_ts)
processed_days(date, processed_at, version)
```

迁移策略：`CREATE TABLE IF NOT EXISTS` + 启动时 `PRAGMA table_info` 逐列补列（`segments.page_text`、`rule_name` 就是这样加的）。

### 5.2 `worktime-raw` v1（Android → 桌面）

```json
{
  "format": "worktime-raw",
  "version": 1,
  "platform": "android",
  "device": { "id": "dev-1a2b3c4d", "name": "SM-S9280" },
  "exported_at": "2026-11-13T18:00:00",
  "days": {
    "2026-11-13": {
      "activity": [
        { "ts": "2026-11-13T09:00:00", "app": "微信", "proc": "com.tencent.mm",
          "title": "", "pid": 0, "idle_sec": 0, "screen": "active" }
      ],
      "focus": [
        { "ts": "2026-11-13T09:00:12", "app": "微信", "title": "", "text_preview": "" }
      ]
    }
  }
}
```

- `activity` 必需、`focus` 可选；`ts` 必须是 `YYYY-MM-DDTHH:MM:SS`。
- 导入：`wt import-raw --file raw.json [--keep]`，然后 `wt process --date 2026-11-13`。

### 5.3 `.wtb`（跨设备时间线包）

明文是 JSON：`{format:"worktime-bundle", version:1, device, created_ts, range, channels, matters, days}`。
加密时二进制布局：`"WTB1" | KDF id(1B) | salt(16B) | nonce(12B) | 密文 | HMAC-SHA256(32B)`，
MAC 覆盖前四段，先验签再解密。

---

## 6. 从零复现（Windows / 任意 Python 环境）

```bash
git clone https://github.com/xlc-c/worktime.git && cd worktime
python -m pip install -r requirements.txt        # 可选：uiautomation/openpyxl
python -m unittest discover -s tests -p "test_*.py" -v     # 期望 68 passed

# 造数据 → 分段 → 报表（不需要真实采集）
python -m wt.cli simulate --date 2026-11-06 --days 3
python -m wt.cli process  --date 2026-11-06 --days 3 --no-llm
python -m wt.cli report   --date 2026-11-06 --period week

# 规则 → 重新处理 → 命中
python -m wt.cli rules add --name "所有 Excel" --app excel --matter "客户A / 对账"
python -m wt.cli rules test --date 2026-11-06
python -m wt.cli process --date 2026-11-06 --no-llm

# 计费
python -m wt.cli matter set --path "客户A" --rate 800
python -m wt.cli invoice --date 2026-11-06 --period month

# 同步（默认关闭，先开再导）
python -m wt.cli sync status
python -m wt.cli sync preview --days 7
python -m wt.cli sync export --days 7 --out ./exports
```

复核页：`python -m wt.cli review` → `http://127.0.0.1:18732/`。

便携 ZIP（必须在装了 CPython 的 Windows 上）：

```powershell
powershell -ExecutionPolicy Bypass -File scripts\package-portable.ps1 `
  -PythonDir C:\Python312 -OutDir dist\WorkTime -Zip
# 产物 dist\WorkTime-v0.2.1.zip，脚本会打印 SHA-256；ZIP 内含 LICENSE/docs/requirements
```

### 没有本地 Python 时怎么跑测试（本机实测方案）

用 Node + Pyodide 跑真实 CPython 3.12：

```js
import { createRequire } from 'node:module';
const { loadPyodide } = createRequire(import.meta.url)('pyodide');
const py = await loadPyodide({ indexURL: pkgDir });      // npm i pyodide
await py.loadPackage(['sqlite3']);                        // 需要 sqlite3 包
// 把仓库拷进 MEMFS 后：sys.path.insert(0, '/work'); unittest discover('/work/tests')
```

注意 Pyodide 的 `hashlib` 没有 `scrypt`/`pbkdf2_hmac`、没有 socket/ctypes：
`crypto.py` 必须带 PBKDF2 纯 Python 兜底，Windows 专属模块只能做编译检查。

---

## 7. Android 端（采集器 v0.1）

- 包名 `com.xlc.worktime`（debug 构建加后缀 `.debug`），`minSdk 26`、`compileSdk 34`、Java 17。
- **零第三方依赖**：不用 AndroidX、不用 Kotlin，只用框架 API，保证 CI 构建稳定。
- 权限：`PACKAGE_USAGE_STATS`（用户在“使用情况访问”里手动开）、`FOREGROUND_SERVICE`、
  `FOREGROUND_SERVICE_DATA_SYNC`、`POST_NOTIFICATIONS`。
- 采集：`UsageCollector.poll()` 用 `queryEvents` 读窗口内的 `ACTIVITY_RESUMED` 事件，
  每次切换写一行 `raw_activity`，另外每分钟写一行“当前应用”心跳（让长时间单一应用也能切段）。
- 展示：`MainActivity` 用相邻样本时间差求和，得到“今天各应用用时”（单段上限 5 分钟，避免误算）。
- 导出：`RawExport` 生成第 5.2 节的 JSON，可复制到剪贴板或走系统分享。
- 暂停：`meta` 表 `collector.paused`，服务与采样都遵守。

本地构建（装了 JDK17 + Android SDK 的机器）：

```bash
cd android && gradle assembleDebug
# 产物 android/app/build/outputs/apk/debug/app-debug.apk
```

手机上：安装 APK → 授予“使用情况访问” → 开始采集 → 一分钟后看今日用量 → 导出 JSON →
电脑上 `wt import-raw --file ...` → `wt process`。

---

## 8. CI：一条推送就出 APK

`.github/workflows/android.yml` 关键点：

1. `on.push.paths: ["android/**", ".github/workflows/android.yml"]` + `workflow_dispatch`。
2. `actions/setup-java@v4`（temurin 17）+ `gradle/actions/setup-gradle@v3`（gradle 8.7），
   不依赖仓库里的 wrapper jar。
3. `gradle assembleDebug --no-daemon --stacktrace 2>&1 | tee build.log`。
4. 成功：`upload-artifact` + `gh release create/upload`（用 `${{ github.token }}`，
   `permissions: contents: write`）。
5. 失败：把 `build.log` 尾部作为 comment 发到标题为 `CI: Android build log` 的公开 issue
   ——这样没有 token 的人也能读日志（Actions 日志接口需要鉴权，issue 不需要）。

**坑（必读）**：`.github/workflows/*` 只能由带 `workflow` scope 的 token 通过 API 写入，
否则 `POST /git/trees` 返回 **404 Not Found**（不是 403）。要么给 token 勾 `workflow`，
要么在网页端新建这个文件。

---

## 9. 没有 git 的环境怎么推（本仓库实际用的方法）

Git Data API，四步（脚本示例：`push-worktime.mjs`）：

1. `GET /git/ref/heads/main` 拿 base commit → `GET /git/commits/{sha}` 拿 base tree。
2. 对每个文件 `POST /git/blobs {content: base64, encoding: "base64"}`。
3. `POST /git/trees {base_tree, tree: [{path, mode:"100644", type:"blob", sha}]}`。
4. `POST /git/commits {message, tree, parents:[base]}` → `PATCH /git/refs/heads/main {sha}`。

要点：

- 细粒度 token 必须 `Contents: Read and write`；写 `.github/workflows/*` 还要 `Workflows: Read and write`。
- 经典 token 勾 `repo` + `workflow`。
- 路径必须是正斜杠、无 `..`、无控制字符；`POST /git/trees` 对任何一个非法条目都会整体 404。

---

## 10. 验证清单（怎么确认“真的跑通”）

| 检查 | 期望 |
|---|---|
| `python -m unittest discover -s tests` | 68 passed |
| `wt simulate → process → report` | 生成 Markdown/CSV，segments > 0 |
| `wt rules add … && wt process` | 输出里 `rules=N`（N>0），`wt rules list` 命中数增加 |
| `wt import-raw --file raw.json` | 打印每天 activity/focus 条数，随后 process 出段 |
| `wt invoice --date …` | 生成 `*-invoice.md/.csv`，合计=工时×费率 |
| `wt sync preview` | 显示“将导出 N 段”，且只含已勾选通道 |
| CI `Android APK` | conclusion=success，Release `android-v0.1.0` 有 22 KB APK |
| Release 资产可匿名下载 | `curl -L <asset_url>` 200 |

---

## 11. 已踩过的坑（省时间用）

| 坑 | 现象 | 处理 |
|---|---|---|
| Android API 26 的 SQLite 不支持 UPSERT | `ON CONFLICT … DO UPDATE` 运行时报错 | 用 `INSERT OR REPLACE` |
| Pyodide 无 `hashlib.scrypt` | 加密测试抛 AttributeError | KDF 加 PBKDF2 纯 Python 兜底 + 信封记录 KDF id |
| Pyodide 无 socket/ctypes | HTTP 服务、Win32 模块无法跑 | 只做编译检查，逻辑测试覆盖纯模块 |
| PowerShell 5.1 `Compress-Archive` | ZIP 条目用反斜杠，部分解压工具出错 | 用 `ZipFile` API 手工建条目、路径统一 `/` |
| 手机端 GitHub token 页面「复制」按钮 | 无障碍点击无效 | 用 `/input` 读剪贴板前先点中图标；实在不行按屏幕文字人工核对 |
| 无障碍注入返回 `INJECT_NO_EFFECT` | 实际已生效（例如删除 token 后 API 立刻 401） | 用外部事实（接口状态码/页面内容）判断，不信返回值 |
| WebView 页面 `dump` 只有浏览器 chrome | 找不到页面元素 | 用 fx/fy 分数坐标点击；`POST /input {"text":...}` 输入 |
| `.github/workflows/*` 推送 404 | 缺 `workflow` scope | 见第 8 节 |

---

## 12. 约束（接手时请保持）

1. **本地优先**：不允许加遥测/上传/自动更新；HTTP 只绑 `127.0.0.1`。
2. **跨设备能力默认关闭**，且逐通道手动勾选（用户明确要求）。
3. **隐私**：不截屏、不抓按键、不读密码框；高熵/密钥类内容不落原文。
4. 采集器与核心解耦：新平台只加采集器 + raw 输出，不改统计口径。
5. 改动必须带测试；发布前跑全量测试并更新 CHANGELOG/README 的数字。

---

## 13. 路线图与扩展点

| 目标 | 做法 |
|---|---|
| macOS | 新采集器：`CGWindowListCopyWindowInfo`（窗口/标题）+ AX API（焦点）+ `pbpaste`；其余复用；需要辅助功能授权与公证 |
| Linux 桌面 | X11 `_NET_ACTIVE_WINDOW`；Wayland 只能到应用级 |
| Android v0.2 | 可选无障碍窗口标题、手机端只读时间线、直接写同步文件夹 |
| 鸿蒙 NEXT | ArkTS 客户端 + `AccessibilityExtensionAbility`，输出同一 `worktime-raw`；HarmonyOS ≤4 直接装 Android APK |
| 团队/多机 | 现有 `.wtb` + `foreign_days` 已能合并报表；下一步做自动 push/pull（保持默认关闭） |

---

*文档随仓库维护；如与代码冲突，以 `wt/` 实现与测试为准。*
