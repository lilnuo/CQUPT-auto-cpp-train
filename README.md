# 重庆邮电大学程序设计平台自动刷题脚本

> 适配站点：https://prg.cqupt.edu.cn （含瑞数 WAF 防护，脚本已自动绕过）

一个能**自动登录 + 自动做题 + 回读得分 + 答错重试**的脚本：启动浏览器 → 过 WAF → OCR 识别验证码登录 → 选作业卡 → 逐题 AI 作答 → 自动提交 → 读回分数，没得分就换思路重答。

当前版本：**v1.4.0**（见 [VERSION](./VERSION) / [CHANGELOG.md](./CHANGELOG.md)）

> **v1.4.0 架构与稳定性更新**：原 `mac/` 与 `windows/` 两套平行副本正式合并为**仓库根目录单一 Go 模块**，macOS / Windows / Linux 共用同一套代码（系统路径差异由 `config/env.go` 按 `runtime.GOOS` 自动适配）；同时修复了上下文取消透传、重答反馈闭环、AI 请求超时、验证码临时文件清理与服务端重试计数累加等问题。
>
> v1.3.0 新增**可选的服务模式**（HTTP + MySQL 队列 + 后台 worker + 进度页）；v1.3.1 起 `schema.sql` 不再内置应用账号口令，`DB_PASSWORD` 为**必填项**。

---

## ⚠️ 风险提示与免责声明（请务必阅读）

- **仅供个人学习交流使用，严禁用于任何盈利目的**。包括但不限于：付费代做、售卖脚本或账号、引流收费、打包成商品分发等，一经发现请勿使用本项目。
- 脚本通过模拟真人操作自动登录并答题，**使用前请自行评估风险**：这可能违反学校/平台的相关规定，存在账号异常、成绩不予认定甚至纪律处理等后果，**一切后果由使用者自行承担**。
- 请**合理使用**。刷题只是应付作业的手段，C++ 与算法基础还是得自己动手写才真正掌握——别让它替代你的学习。
- 本项目按「现状」提供，作者不对使用本脚本造成的任何直接或间接损失负责。

## ⭐ 求个 Star

如果这个脚本帮你省下了时间，欢迎在仓库右上角点个 **Star ⭐** 支持一下。
你的 star 就是作者继续维护、适配新题型的动力，感谢 🙏

---

## 支持平台与题型

### 跨平台支持（单一代码库）

v1.4.0 起不再区分 `mac/` 与 `windows/` 目录，**直接在仓库根目录运行即可**。浏览器路径、Python 解释器探测与进程锁检查全部收敛在 `config/env.go` 与 `train/preflight.go`，已验证 macOS (`darwin/arm64`)、Windows (`windows/amd64`)、Linux (`linux/amd64`) 三平台编译通过。

### 支持题型

| 题型 | 命令 | 说明 |
|------|------|------|
| 选择 / 填空题（整页内嵌题） | `go run .` | 自动识别选项字母 / 填空内容，自动提交，回读得分 |
| 程序片段编程题 | `go run . -mode=progap` | AI 补全代码中嵌的空，提交后读判题回显，未通过可带回显重做 |

---

## 环境准备与快速开始

### 1. 前置依赖

1. **Go**：到 https://go.dev/dl/ 安装 Go（项目使用 Go 1.26+），终端验证 `go version`。
2. **Google Chrome**：安装 Chrome 浏览器（Windows 下会自动探测 `%LOCALAPPDATA%\Google\Chrome\Application\chrome.exe`、`Program Files` 及 Edge；macOS 自动探测 `/Applications/Google Chrome.app`；也可通过 `CHROME_PATH` 手动指定）。
3. **Python 3 + ddddocr（验证码识别）**：
   - Windows 安装 Python 时务必勾选 **Add Python to PATH**。
   - 安装依赖：
     ```bash
     pip install ddddocr
     ```
   - 脚本会自动探测 `PYTHON_BIN` → 本机 venv → 系统 `python` / `py` / `python3`。
4. **火山引擎 API 凭据**：到 https://console.volcengine.com/ark 开通服务（有免费额度），创建 **API Key** 和 **模型接入点 ID（Model ID）**。

### 2. 配置并运行

**macOS / Linux：**

```bash
cp .env.example .env        # 填入 ARK_API_KEY 和 ARK_MODEL_ID
go run .                    # 刷选择/填空题；程序题用 go run . -mode=progap
```

**Windows（PowerShell）：**

```powershell
copy .env.example .env      # 用记事本或 VS Code 填入 ARK_API_KEY 和 ARK_MODEL_ID
go run .                    # 刷选择/填空题；程序题用 go run . -mode=progap
```

按提示输入学号、密码、想刷的题目数量（建议先填 1~3 验证，确认没问题再放量）。

> ⚠️ **Windows 运行前请先关闭所有已打开的 Chrome 窗口**：如果已有 Chrome 在运行，新启动的进程会把网址转给旧实例，导致调试端口未开启、脚本无法连接。

---

## 项目结构

```text
.
├── main.go              # CLI 入口（薄壳）：解析参数、交互式问答、打印结果
├── train/               # ★ 刷题流程本体（CLI 与服务端共用）
│   ├── api.go           #   对外接口：Run / Request / Result / 进度事件 / 哨兵错误
│   ├── train.go         #   登录 + 过 WAF + 选择/填空题 + 得分闭环
│   ├── progap.go        #   程序片段编程题 + 判题回显解析与带反馈重答
│   └── preflight.go     #   启动浏览器前的占用闸门（端口 / profile 锁探测）
├── config/              # ★ 全部可调项的集中地
│   ├── config.go        #   环境变量读取 + Config + 重答策略判定
│   ├── site.go          #   站点 DOM 契约（选择器/XPath/正则/文案）+ 所有超时参数
│   └── env.go           #   跨平台差异唯一来源（Chrome 路径 / Python 探测 / profile 目录）
├── ai/                  # 大模型调用
│   ├── ai.go            #   统一入口：Answer / AnswerChoice / AnswerMulti / AnswerBlanks / AnswerCode
│   └── prompts.go       #   Prompt 集中管理与外部覆盖（prompts.json）
├── ocr/                 # ddddocr 验证码识别（Python 脚本封装）
├── server/              # 服务模式（可选）：HTTP + MySQL 队列 + worker + 进度页
├── tools/               # 排查用的小工具（cdpdiag / aitest / attachtest / logindump / wafprobe）
├── prompts.example.json # Prompt 模板，由 go run . -prompts-init 生成
├── .env.example         # 环境变量配置模板
├── VERSION              # 当前版本号
└── CHANGELOG.md         # 版本更新日志
```

**改一个东西该去哪里：**

| 想改什么 | 改哪里 |
|---------|-------|
| 站点改版了，选择器失效 | `config/site.go` |
| 嫌某步等太久 / 太快 | `config/site.go` 的 `Timeout*` / `Poll*` 常量 |
| 模型回答风格不对 | `prompts.json`（不用改代码） |
| 觉得重答太激进 / 太保守 | `.env` 的 `REANSWER_THRESHOLD` / `MAX_ANSWER_TRY` |
| 换 Python 或 Chrome 路径 | `.env` 或 `config/env.go` |

---

## 配置说明

在根目录通过 `.env` 读取配置（模板见 [.env.example](./.env.example)）：

```env
ARK_API_KEY=你的火山引擎API-Key
ARK_MODEL_ID=你的模型接入点ID
```

其它可选环境变量（完整默认值见 `config/config.go`）：

| 变量 | 默认 | 作用 |
|------|------|------|
| `ASSIGN_KEYWORD` | `刷题` | 有多张作业卡时按标题关键词选卡 |
| `CHROME_PATH` | 自动探测 | 自定义浏览器可执行文件路径 |
| `CHROME_USER_DATA` | `.chrome-profile` | 浏览器 profile 目录，登录态存这里 |
| `CDP_PORT` | `9223` | 调试端口 |
| `CDP_URL` | 空 | 填了就接入一个已开着的浏览器，跳过自动登录 |
| `PYTHON_BIN` | 自动探测 | 自定义 Python 解释器（跑验证码识别用） |
| `REANSWER_THRESHOLD` | `0` | 得分 ≤ 此值即重答；`-1` = 从不重答 |
| `MAX_ANSWER_TRY` | `2` | 单题最多作答次数（含首次），最小 1 |
| `PROMPTS_FILE` | `prompts.json` | Prompt 覆盖文件路径 |
| `LOG_FORMAT` | `text` | 日志格式：`text` / `json` |

> **想要「和旧版完全一样」的行为**：设 `MAX_ANSWER_TRY=1` 或 `REANSWER_THRESHOLD=-1`，即只答一次不回读重试。

运行参数：

| 参数 | 作用 |
|------|------|
| `-mode=quiz` | 默认，整页选择/填空题 |
| `-mode=progap` | 程序片段编程题 |
| `-mode=progapdump` | 仅 dump 第一道程序题页面到 `progap.html`（调试） |
| `-dump` | quiz 模式下 dump 答题页到 `page.html`（调试） |
| `-log-json` | 日志改输出 JSON（等价于 `LOG_FORMAT=json`） |
| `-prompts-init` | 生成 `prompts.example.json` 并退出，不跑流程 |

### 调 Prompt 不用改代码

```bash
go run . -prompts-init      # 生成 prompts.example.json
mv prompts.example.json prompts.json
# 编辑 prompts.json，只写你想改的那几条，其余留空/不写即用内置默认
go run .
```

### 答错记录

次数用尽仍未得分的题会追加写到工作目录的 `wrong_answers.md`（题干 + 模型答案 + 得分），方便事后人工复盘。该文件已在 `.gitignore` 中排除。

---

## 服务模式（可选，v1.3.0 新增）

命令行用法**没有任何变化**。这一节是给「想让机器排队慢慢刷、多个人提交任务」的场景准备的。

为什么需要排队：一次刷题要独占一个 Chrome 进程、一个 profile、一个调试端口，所以一台机器上并发不了。通过 MySQL 队列把任务串行化，提交方立刻拿到任务 ID 轮询进度。

```bash
# 1) 建库建表（只需一次；Windows PowerShell 用 Get-Content server\schema.sql | mysql -uroot -p）
mysql -uroot -p < server/schema.sql

# 2) 自己建应用账号并授权（口令自己定；仓库里不提供默认口令）
mysql -uroot -p -e "CREATE USER 'cqupt_app'@'localhost' IDENTIFIED BY '你的口令';
  GRANT SELECT, INSERT, UPDATE, DELETE ON cqupt_train.* TO 'cqupt_app'@'localhost';"

# 3) 配置服务端环境（与 CLI 的 .env 分开，含密钥与数据库口令）
cat > server.env <<'EOF'
TASK_SECRET=至少32个字符的随机串，用 openssl rand -hex 32 生成
DB_USER=cqupt_app
DB_PASSWORD=第 2 步你设的那个口令
EOF
# Windows 注意：用记事本或 VS Code 按 UTF-8 无 BOM 保存，不要用 PowerShell 5.1 的 Out-File -Encoding utf8

# 4) 起服务
go run ./server
```

| 接口 | 作用 |
|------|------|
| `POST /api/tasks` | 提交任务，返回 `202 Accepted` + 任务 id |
| `GET /api/tasks/{id}` | 查状态与进度 |
| `GET /api/tasks/{id}/results` | 查逐题结果 |
| `DELETE /api/tasks/{id}` | 取消（只能取消还没开跑的） |
| `GET /` | 进度页（人看的） |
| `GET /healthz` | 健康检查 |

设计取舍、可靠性机制（重试退避 / 续租心跳 / 僵死回收 / 优雅退出排空）、密码加密存储与已知限制，详见 **[`server/README.md`](./server/README.md)**。

> ⚠️ 进度页**没有鉴权**，服务默认只监听 `127.0.0.1`。要对外暴露必须先加认证，否则任何人都能看到所有学号与错误信息。

---

## 开发与维护指南

1. **单一主代码库**：所有平台共用根目录同一套代码；平台差异只放在 `config/env.go` 与 `train/preflight.go` 中。
2. **本地自测与交叉编译**：
   ```bash
   go vet ./...
   go test -race ./...
   # 需要跑 MySQL 队列测试时显式传入 DSN：
   CQUPT_TEST_DSN='cqupt_app:口令@tcp(127.0.0.1:3306)/cqupt_train?parseTime=true&loc=Local&charset=utf8mb4' go test -race ./...
   ```
3. **版本发布规范**：每次改动在 [CHANGELOG.md](./CHANGELOG.md) 登记并更新 [VERSION](./VERSION)（SemVer：结构性重构或新功能升次版本号，修 Bug 升修订号），然后打 tag 推送：
   ```bash
   git add -A
   git commit -m "v1.4.0: 合并单一主代码库与上下文取消/重答/状态一致性修复"
   git tag v1.4.0
   git push && git push --tags
   ```
4. **密钥不入库**：`.env`、`server.env`、`.env.server`、`prompts.json` 与 `wrong_answers.md` 均已由 `.gitignore` 排除。

---

## 常见问题

- **白屏 / 页面为空**：站点有瑞数 WAF，脚本采用「原生启动 Chrome 过挑战再接管」的方式绕过，启动后请耐心等约 20 秒，不要去动弹出的浏览器窗口。
- **报错「建立浏览器控制连接失败」**：先跑 `go run ./tools/cdpdiag -headless`（不弹窗口），它会逐层报告卡在哪一步。最常见成因是 **profile 或调试端口被另一个 Chrome 占着**——退出所有 Chrome，或用 `CDP_PORT` / `CHROME_USER_DATA` 换一组端口与 profile。
- **Windows 上连不上浏览器**：运行前先**关掉所有 Chrome 窗口**（必要时在任务管理器结束残留的 `chrome.exe`）。
- **验证码识别失败**：脚本自动重试 4 次，仍失败会停下来让你在浏览器里手动登录，登录后自动继续。
- **换更强的模型**：改 `.env` 里的 `ARK_MODEL_ID` 指向别的接入点即可（模型太弱可能得 0 分）。
- **某题反复重答还是 0 分**：会被记进 `wrong_answers.md`。可换更强模型，或调高 `REANSWER_THRESHOLD` 让它多试几次。
- **想省 token**：设 `MAX_ANSWER_TRY=1`，即只答一次、不回读重试。

---

## 效果图

![show](img/show.png)
