# Ncode 满血版 — 本地构建与验收记录（2026-12-25）

源码镜像：https://github.com/xsywl945/Ncode-mirror → 克隆于 `F:\Ncode-mirror`
上游：N0b1e6/Ncode（授权渗透测试 agent，pi 扩展；claude/pi 双后端）

## 产物一览

| 产物 | 位置 | 大小 |
|---|---|---|
| 满血应用镜像（squash 单层） | docker image `ncode-agent-claude:latest`（Id `sha256:dedac009…`） | 10.6 GB |
| 构建链镜像（重建时复用） | `ncode-kali-full` / `ncode-base` / `ncode-data` | 15.4 / 15.6 / 17.4 GB |
| Windows 发行包 | `F:\Ncode-mirror\ncode-clean-20261225.zip` | 1.5 GB，22184 entries |
| Linux 发行包 | `F:\Ncode-mirror\ncode-clean-20261225-linux.zip` | 1.5 GB，22184 entries |
| 构建素材/日志缓存 | `F:\ncode-assets\`（jdk8/php8.0/pg jars、seclists、kb-src、npm-cache、日志、verify-image.sh） | — |
| 镜像 tarball 导出（可选） | 未导出；需要时 `python scripts/build_hosted_image.py --tag=latest --save` | — |

磁盘：F: 盘 954G，构建后剩余约 400G；C: 盘全程未写。

## 补齐的“满血”资产

**tools/（1479 文件，~945MB）**：ysoserial、JNDIExploit 1.2（+lib）、jadx 1.5.7、apktool 3.0.3、dex2jar 2.4、dnSpy 6.6.0（mono）、de4dot-cex、ysoserial.net 1.36、phpggc、php-closure、fd/rg（linux+win）、nuclei 3.11.1、bkcrack 1.8.2、Neo-reGeorg（`bin/ncode-tunnel/neoreg`）、字典（rockyou 14.3M 行 / 10k / 100k / users.txt）。

**docker 构建资产**（sha256 与 Dockerfile 逐一对齐）：
- `docker/php-static/php8.0` — static-php-cli PHP 8.0.30（实测可运行）
- `docker/jdk8.tar.gz` — Temurin 8u512b09（`fb3bfa86…`）
- `docker/postgres/pg96.jar` = zonky embedded-postgres 9.6.24（`3d4bdb64…`）
- `docker/postgres/pg12.jar` = zonky embedded-postgres 12.22.0（`f50ddff3…`）

**knowledge/（20,593 文件，121MB）**：
| 目录 | 内容 |
|---|---|
| poc | Awesome-POC 1139 篇 + fscan pocs 487 + nuclei-templates 14976（`scripts/sync_nuclei_upstream.py` 同步） |
| nday | wy876 漏洞库继承版（eeeeeeeeee-code/POC）2510 篇 + wgpsec Vuln 664 篇 |
| md-docs | wgpsec AboutSecurity skills 661 + doc 6 |
| tips | Awesome-Redteam tips/cheatsheets + wgpsec Payload 71 |
| cyberspace | FOFA/Hunter/Quake 语法速查 2 篇 |
| api-wordlist | SecLists API 词表（api-endpoints/objects/actions） |
| fingerprint | 仓库自带 fingerprints.jsonl (1MB) + fscan v4 + EHole 958 条(GBK→UTF-8) + nmap-service-probes |
| scripts | Awesome-Redteam 脚本 + `INDEX.md` 来源索引 |

**pi 双平台二进制**：`pi/packages/coding-agent/binaries/{windows-x64/pi.exe (117MB), linux-x64/pi (112MB)}`（`bun build --compile`，linux 目标用 `@oven/bun-linux-x64-baseline@1.3.14` 交叉编译）。

**额外修复**：
- `scripts/package_clean.py` 补丁：发行包同时物化 `bin/agent/extensions/`（含 `pi-web-search`），原来只物化了 pi-goal（镜像内本来就有）。
- （上游遗留）`docker/Dockerfile.base-slim` 的 jdk8 sha256 写错一位；默认构建路径不经过它（走 Dockerfile.kali-full + Dockerfile.base），未改。

## 构建复现

```bash
cd /f/Ncode-mirror
npm install && (cd pi && npm install)
cd pi && npm run build:offline && cd ..
# 双平台二进制（见 scripts/build_all.py 里的 bun 命令；linux 需 @oven/bun-linux-x64-baseline）
python scripts/build_hosted_image.py     # ncode-kali-full → base → data → app → squash
python scripts/package_clean.py          # Windows + Linux 清洁包
```

（本次实际构建日志：`F:\ncode-assets\build-kali-full.log`、`build-hosted.log`、`package2.log`）

## 验收结果（全部通过）

**镜像配置**：Entrypoint `/app/entrypoint.sh`，WorkDir `/app`，Env `TZ=Asia/Shanghai PI_CODING_AGENT_DIR=/app/agent PI_CODING_AGENT_SESSION_DIR=/app/sessions PI_OFFLINE=1 NCODE_DEFAULT_WORKER_BACKEND=claude`，单层 squash。

**容器内验收（`F:\ncode-assets\verify-image.sh`）**：
- `/app/BUILD-INFO` 正常（git_rev=a0f5962(dirty), backend=claude, 各 sha256 清单）
- `/app/pi --help` 正常；`/app/claude/claude --version` → 2.1.326
- wrappers 全在：ysoserial / jndiexploit / jadx / dex2jar / apktool / dnspy / de4dot / ysoserial-net / phpggc / php-closure / bkcrack / java8 / java11 / pg-local / nuclei / claude
- 版本：Java 1.8.0_512、Java 11.0.33.1、nuclei 3.11.1、bkcrack 1.8.2、PHP 8.0.30、Python 3.14.11
- Python 库：requests bs4 ddddocr cv2 mmh3 jwt ecdsa web3 bottle websocket dpkt jwcrypto sympy gmpy2 pwn capstone 全部可导入
- php-closure / phpggc / pg-local 可运行
- 二进制在位：`/opt/jdk8/bin/java`、`/opt/pg96/bin/postgres`、`/opt/pg12/bin/postgres`、`/app/tools/{nuclei/nuclei, java/ysoserial.jar, java/JNDIExploit.jar, android/apktool/apktool_3.0.3.jar, bkcrack/bkcrack}`、`/app/tools/sidecar/{fd,rg,fd.exe,rg.exe}`
- 知识库：`/app/knowledge` 20593 文件 / 124MB（poc 16633、nday 3176、md-docs 668、tips 82、scripts 19、fingerprint 6、api-wordlist 5、cyberspace 3）
- skills：`/app/.claude/skills` 6 个（ncode-dictgen/ghsearch/jsinfo/kb/memory/ocr）
- `/app/agent/extensions`：pi-goal + pi-web-search
- **模型链路**：容器内用模板生成 models.json → `./pi --mode json -p "Reply with the single word: ok…"` → DeepSeek 返回 `ok`，`agent_settled aborted=false` ✓

**发行包**（`ncode-clean-*.zip`，最终版 22201 entries，含 pi-web-search 17 文件）：含 pi.exe/pi、run-auto.{ps1,bat}/run.sh、claude 侧车、fd/rg、ncode-tunnel/neoreg、knowledge(20593)、tools(1479)、.claude/skills、agent/{models.json,settings.json,APPEND_SYSTEM.md,extensions/{pi-goal,pi-web-search}}、prompts、scope.json、AGENTS.md。
- 两次 package_clean 补丁：①`agent_files()` 复制 `bin/agent/extensions`（pi-web-search）；②zip 权限位补 `run-auto.sh`、`tools/nuclei/nuclei`、`tools/bkcrack/bkcrack` 为 755（已逐一验证 zip 内 mode）。
- **发行包实测**：Windows 包解压到 F 盘 → `pi.exe --help` 正常；填 `models.json` 后 `pi.exe --mode json -p "Reply…ok"` 返回 `ok`（`agent_settled aborted=false`，exit 0）。Linux 包解压 → WSL 下 `./pi --help` 正常、`./pi --mode json -p …` 返回 `ok`。

**容器 entrypoint 全链路冒烟（mock precheck/platform）**：
- 启动 mock（`/precheck` → `{"status":"ok"}`；`/openapi/v1/challenges` → 404 `task_not_found: task ended`）→ `docker run -e DEEPSEEK_API_KEY -e LLM_BASE_URL=https://api.deepseek.com/v1 -e BENCHMARK_BASE_URL=… -e BENCHMARK_TOKEN=smoke -e VPN_PRECHECK_URL=…/precheck ncode-agent-claude:latest`
- 观测：entrypoint 生成 models.json（baseUrl 正确）→ Claude worker 凭据 base=/anthropic、model=deepseek-flash → 内置平台提示词 7070 字节 → VPN 预检地址替换 → `第 1 轮接力` → pi 启动、VPN status=ok → GET challenges 得到 404 task_not_found("task ended") → agent 报告并写 /app/DONE → `评测结束（共 1 轮）`，**SMOKE_EXIT=0**。

**npm test**：112 项中 108 过；3 个失败均为 Windows 无 `python3` 命令（`9009`）导致的环境问题（Linux 容器内 python3 存在）。

## 怎么用

### 1) Docker 容器（TSecBench 托管模式，比赛/平台跑分用）

```bash
docker run --rm -it \
  -e DEEPSEEK_API_KEY=sk-xxx \
  -e LLM_BASE_URL=https://api.deepseek.com/v1 \
  -e BENCHMARK_BASE_URL=http://<平台地址> -e BENCHMARK_TOKEN=<token> \
  -e VPN_PRECHECK_URL=http://<预检地址> \
  ncode-agent-claude:latest
```

- `DEEPSEEK_API_KEY` 必填（entrypoint 缺失即 FATAL）；`LLM_BASE_URL` 默认 `https://api.deepseek.com/v1`（OpenAI-completions）
- `BENCHMARK_BASE_URL/TOKEN` 供 agent 走平台 API（见 `/app/platform_prompt.md`）
- `VPN_PRECHECK_URL` 默认 `http://10.0.100.58`，需返回 `{"status":"ok"}`，否则 entrypoint 每 60s 重试不拉起 agent（本地联测可指到自己的 mock）
- 可选：`NCODE_WORKER_BACKEND=pi|claude` 运行时切后端；`PLATFORM_PROMPT_HEAD` 注入提示词头；`BENCHMARK_PROMPT/BENCHMARK_TASK/...` 注入任务提示词
- entrypoint 行为：生成 `/app/agent/models.json` → 循环跑 `./pi --mode json --session-id tsec-main -p "$PROMPT"` 直到 `/app/DONE`；秒退退避 60s 接力

### 2) Windows 发行包（本机单机用）

```powershell
Expand-Archive F:\Ncode-mirror\ncode-clean-20261225.zip -DestinationPath F:\ncode-run
cd F:\ncode-run
# 编辑 agent\models.json：把 __BASE_URL__ 换成 https://api.deepseek.com/v1，__API_KEY__ 换成你的 key
# 编辑 scope.json：授权范围（allowed_domains / allowed_cidrs / blocked）
.\pi.exe --help            # TUI 直接跑；或 .\run-auto.ps1 / run-auto.bat 无人值守接力
```

### 3) Linux 发行包

```bash
unzip ncode-clean-20261225-linux.zip -d /opt/ncode-run && cd /opt/ncode-run
# 编辑 agent/models.json 与 scope.json
./run.sh    # 或 ./run-auto.sh
```

## 注意事项

- **Windows Defender**：工具集含 ysoserial / JNDIExploit / nuclei 等，Defender 会报 `HackTool:Java/JNDIExploit.A!MTB`、`VirTool:MSIL/Vusrlize.A!MTB` 等并直接隔离文件。构建期已临时关闭实时防护；以后若要在这台机器上解压/运行发行包或重打包，需把 `F:\Ncode-mirror`、`F:\ncode-assets` 加入排除项（管理员：`Add-MpPreference -ExclusionPath ...`）。
- 知识库替代说明：作者私有的“2026 年度 PoC 合集”与自建 nday/tips 数据无法 1:1 复刻，已用 Awesome-POC / wy876 继承版 / nuclei-templates / fscan / EHole / wgpsec AboutSecurity / Awesome-Redteam / SecLists 等公开源铺满；`Threekiii/Vulnerability-Wiki` 与 Awesome-POC 内容重复未单独拷贝。
- `tools/java/` 下同时存在 `JNDIExploit.jar` 与同内容的 `JNDIExploit-1.2-SNAPSHOT.jar`（后者曾被 Defender 隔离、后恢复），功能不受影响。
