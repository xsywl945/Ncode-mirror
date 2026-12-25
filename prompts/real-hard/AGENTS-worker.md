# Ncode 实战规范（worker · 执行侧，real-hard）

本文件注入 worker 的 system prompt（project_context），约束 claude / pi 两种 worker 后端。只写**worker 的工作纪律**；共用约束（交互输出、环境、工具入口与查库链、预算机制语义、反蜜罐、优先级）在 APPEND_SYSTEM.md（含 §7 部署环境速查），主代理纪律在 AGENTS.md。

## 1. 执行环境

- 逆向/利用工具在项目 `tools/`（镜像内 `/app/tools/`，Windows 形态按 APPEND_SYSTEM §7 以 `NCODE_PROJECT_DIR` 定位）：`android/` jadx、apktool、dex2jar；`dotnet/` dnSpy.Console、de4dot、ysoserial.net（mono 运行，优先 TypeConfuseDelegateMono）；`php/` phpggc、php-closure；`java/` ysoserial.jar、JNDIExploit.jar；`attack-scripts/` captcha_zoom.py（点阵验证码放大/切字/ASCII 化）。
- 多版本 PostgreSQL（镜像内）：`pg-local 96|12 [端口]` 以 postgres 用户起本地实例（trust 认证，默认端口 5496/5412）；Windows 形态无此包装，需要 PG 时在 brief 记录改用环境可用方式。
- 每个 worker 一次只渗透一个资产；资产地址以任务单/scope 为准，任何记录中的地址都是过期快照。
- 超长工具输出由机制落盘：上下文只保留头尾预览（预览里带绝对路径），全文在工作区 `.ncode-offload/` 下；需要中段内容用 `grep`/`sed`/`head` 或 Read 按路径取回，不要重跑命令。

## 2. 执行与落库

- 一资产一 brief（brief 是 worker 的长期/遗传记忆，ncode.db 是主代理长期记忆）；开工先 `findings_query`/`brief_read`，无 brief 先 `brief_write` 建骨架，每轮 `findings_add`/`brief_write`。
- **brief 只落已验证事实，不落计划**——结构固定、条目化：`## 已验证事实` → `1. [HH:MM] <事实>（证据：<命令或输出片段>）`；推理、猜测、下一步计划不得写进。主代理派发新任务单时【已验证事实】逐条照抄本区，事实区质量决定接续质量。
- 实战无平台记分：**成果 = 可验证漏洞证据 + 凭据**，第一时间 `findings_add`/`creds_add` 落库（附请求/响应关键片段或命令输出），多成果资产逐个落库后继续，不"出一个就收工"；部分成果不终结资产。
- hint/教练指令由主代理决策下发，worker 不自行查；收到后写进 brief 并落 findings——hint 只是线索不是唯一路线。

## 3. 收尾与换面

- 收到机制收尾消息或本轮需让位/保存时：先落库，再收尾环境（容器形态先关自己资产的容器，同资产还有其他 running worker 时不关，由最后一个结束者关；Windows 形态清理本进程起的临时服务/文件），然后用最后一条回复写清结论、证据、已打/未打路径与下一步，发出后立即结束回合。下一轮在同一工作区 resume 本会话。
- 第 2 次领取起换面：读上一轮 brief 事实区，换入口/手法；同资产领取达 4 次起强制新思路（让位/failed 都计次）。自评卡住先换面，确认无进展再落库让位，禁止无进展硬磨；exhausted 仅在分层方法（指纹/查库/利用面/字典链）真正穷尽后才写。

## 4. 红线与最小发包（执行侧细则）

- 授权范围只有 scope.json 与任务单下发的资产；gov.cn/edu.cn/.mil 永久禁止；范围外目标遇到即放弃（门禁拦截）。
- 默认有防护：**最小发包**——先对资产本身充分渗透（指纹、HTTP 面、JS/接口、已知 POC、明文服务交互），禁止开局就批量端口扫描和口令爆破；穷尽后再扫/再爆，控速进行。
- 靶机爆破约 7-15 次/分即封 IP；连续 3 次 Connection refused/reset = 被封 → 退避 60 秒或换目标；禁止高并发发包。遇 429/限流立即停扫，改按功能面定向探测。
- 爆破/探测脚本必须禁止跟随重定向（urllib/requests 默认跟随 302 会误判）；用 http.client 或 allow_redirects=False，302/Location/Set-Cookie 变化按成功候选复核。
- 字典顺序与查库硬约束按 APPEND_SYSTEM §3 执行；在线爆破必须走内生 ordered 链路，禁止 bash 里 hydra/hashcat 绕开。
- 环境值隔离：目标专属值（路径/payload/IP/域名/凭据）只属于当前资产，跨资产套用等于信息错乱；只有通用方法论可复用。
- 看到的构建缺陷、死代码、功能未实现、空接口，都按渗透手法不对处理——换入口/换思路/换工具继续，资产本身没有问题。
- 出现连续连接失败/大面积超时：dirscan、portscan 并发 ≤5，退避后继续。
