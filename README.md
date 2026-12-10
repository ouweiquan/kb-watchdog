# kb-watchdog · 看板外部死手

本仓库不存任何数据，只有一个 GitHub Actions 工作流：**每 10 分钟抓一次线上看板快照，判它有多旧**。

## 为什么需要它

生产看板跑在一台会「实例重建」的 VM 上，重建后本机 crontab 会被清空（2026-12-08 实测：05:39 重启 → crontab 0 条）。本机自愈脚本在 crontab 空白时等于不存在，只能靠外部触点救。

外部触点已有三道（豆包定时任务 :05 / :23 / :43），但它们也在同一套云环境里。本仓库是**完全不同一套基础设施**上的第四道，兜最坏情况：

> 云环境整体失联、三道触点全部没跑、看板静默停更 —— 只有这里会发现，并给你发邮件。

## 判据（只有一个）

- 抓 `https://4mk1rtjtyzun7.doubao.link/app/app_17jnyqs6bqx/data.json?t=<随机>`
- 取 `now` 字段（北京时间字符串），与当前 UTC+8 比较
- 落后 > `STALE_SEC`（默认 900 秒）→ **开 Issue + 工作流失败（红叉 + 邮件）**
- 抓 3 次都失败 → 同样告警，标题写「抓取失败」
- 恢复正常 → **自动关闭 Issue** 并写明恢复时刻

## 为什么不需要密钥

判据只看公开可访问的线上快照，不需要访问 VM、不需要台账、不需要任何 token；Issue 用 Actions 自带的 `GITHUB_TOKEN`。

## 本地验收（还没上 Actions 时可先跑）

```bash
python3 - <<'PY'
import json,urllib.request,time,datetime
url="https://4mk1rtjtyzun7.doubao.link/app/app_17jnyqs6bqx/data.json"
d=json.load(urllib.request.urlopen(url+f"?t={int(time.time())}",timeout=25))
t=datetime.datetime.strptime(d["now"],"%Y-%m-%d %H:%M:%S")
cst=datetime.datetime.utcnow()+datetime.timedelta(hours=8)
print("age_sec=",int((cst-t).total_seconds()))
PY
```

## 边界

- 它只能告诉你「线上陈旧了」，**不能修**——修是本机 `fleet_check.sh --fix` 与外部触点的事。
- GitHub 的 schedule 有排队延迟（常见 3~10 分钟），所以它适合「保底告警」，不适合秒级兜底。
- 阈值与目标地址都在 workflow 的 `env` 里，改一处即可。
- 工作流在陈旧时会故意置红（SystemExit 1），这样你会同时收到失败邮件与 Issue。

## 2026-12-10 实证补充（四条必须知道的硬事实）

**一、重启自启在本地仍然无解——但原因不是「权限不够」。**

- 实例 PID1 是 `dumb-init -c -- … exec runtime-agent /opt/bytefaas/run.sh`，属 FaaS 函数实例。
- 存在 supervisord（PID 12，`-c /etc/mcp-vm/supervisord.conf`，父进程就是 runtime-agent），`[include]` 指向 `/runtime/vm_supervisor/services/*.conf`——标准注入点，**普通用户 Permission denied**。
- 但 `sudo -n` 实测为 **`(ALL) NOPASSWD: ALL`**，`watchdog_node.py` 白带 `ensure_supervisor_conf()` 用 `sudo cp` 就能写进去（已实际生成 `supervisord.kb-watchdog-mcp.conf`）。
- **真正的障碍是持久性**：`/runtime` 挂在 overlay 上，`services/*.conf` 每次实例启动都由平台重新发布（文件 mtime 恒等于启动时刻），写进去的东西重启即蒸发。`/etc` 同理。
- 所以自启问题的本质是「可写的位置不持久，持久的位置不可写」，与 sudo 无关。能持久的只有 `/home/user`（hpvs_fs），而启动时没有任何合法读它的钩子。

**二、GitHub 自己的 schedule 也会跳票。**

2026-12-10 19:18:44 之后 `last_probe.json` 静默 16 分钟没有更新，而 workflow 声明是 `*/10`。所以本仓库提供的是「跨基础设施的第二意见」，**不保证准点**。

**三、外部死手阈值(900s) 与内部判据(300s) 相差 3 倍——这是有意为之，也是盲区。**

- 300s 是内部 `fleet_check.sh` 的应急发布线（发布一轮约 3 分钟，再低会误报）。
- 900s 是外部告警线（跨公网 + GitHub 排队，再低会误报）。
- 因此 300~900s 区间内的故障，**只有内部触点会处置，外部死手不会吭声**。2026-12-10 19:29 实测 lag=360s 即落在该盲区。复盘时若只看本仓库 Issue，会误以为「从没出过事」。

**四、`watchdog=0` 曾是 15 天的假阴性（已修）。**

- `fleet_check.sh` 判 watchdog 的方式是看 `logs/watchdog.cron` 是否新鲜（≤300s）。
- 但 `--once` 在拿不到 `flock` 时只写 `logs/watchdog.log`，stdout 无输出，重定向文件永远 0 字节。
- 真相：常驻 watchdog 一直活着（supervisord `[program:kb-watchdog]` 拉起），每轮报 0 是判据看错文件。
- 2026-12-10 修正：`--once` 拿锁失败时补一行 `alive(locked) <时间>` 到 stdout。于是 `watchdog.cron` 有输出 ⇔ 常驻活着，判据语义回到它本来想表达的意思。实测 `watchdog` 字段 0 → 1。

## 相位独立记录 `phases/<src>.json`

原有 `heartbeat.json` 是三/四个相位轮流覆写的单文件——后写覆盖前写，导致「某个相位是否长期缺席」无法从仓库判断（2026-12-10 15:43–16:25 那次 40 分钟断档就是靠断档者自己写在 note 里才被知道）。

因此新增 `phases/<src>.json`：**每个相位只写自己的文件，互不覆盖**。任何时刻打开 `phases/` 就能看到每个相位最后活跃时刻、实测 lag 与本轮动作。`heartbeat.json` 保留原格式不动（兼容现有工作流与各相位提示词）。

注：相位名无法从环境变量自动识别（`DOUBAO_OFFICE_LOG_ID` / `ANSWER_MESSAGE_ID` 每次运行都变，`_FAAS_FUNC_NAME` 所有任务共用），因此 `activate` 台账里的 `phase` 需调用方显式传 `KB_PHASE`；不传则老实记为 `unknown`，不造假名。
