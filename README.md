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

## 2026-12-10 实证补充（六条硬事实）

**一、重启自启在本地无解——但原因不是「权限不够」。**

- 实例 PID1 是 `dumb-init -c -- … exec runtime-agent /opt/bytefaas/run.sh`，属 FaaS 函数实例。
- 存在 supervisord（PID 12，`-c /etc/mcp-vm/supervisord.conf`），`[include]` 指向 `/runtime/vm_supervisor/services/*.conf`——标准注入点，**普通用户 Permission denied**。
- 但 `sudo -n` 实测为 **`(ALL) NOPASSWD: ALL`**，`watchdog_node.py` 自带的 `ensure_supervisor_conf()` 用 `sudo cp` 已实际写进过该目录。
- **真正的障碍是持久性**：`/runtime` 在 overlay 上，`services/*.conf` 每次实例启动都由平台重新发布（mtime 恒等于启动时刻），写进去的东西重启即蒸发。`/etc` 同理。
- 本质是「可写的地方不持久，持久的地方（`/home/user`）启动时没有合法钩子读」。

**二、GitHub 自己的 schedule 也会跳票。**

2026-12-10 19:18:44 之后 `last_probe.json` 静默 16 分钟没有更新，而 workflow 声明是 `*/10`。本仓库是「跨基础设施的第二意见」，**不保证准点**。

**三、外部死手阈值(900s) 与内部判据(300s) 差 3 倍——有意为之，也是盲区。**

300~900s 区间内的故障只有内部触点会处置，外部死手不吭声。2026-12-10 19:29 实测 lag=360s 即落在该盲区；20:00 的 480s 已越线。

**四、`watchdog=0` 曾是 15 天的假阴性（已修）。**

- `fleet_check.sh` 看 `logs/watchdog.cron` 是否新鲜，但 `--once` 拿不到 `flock` 时只写 `watchdog.log`，stdout 无输出 → 该文件永远 0 字节（mtime 停在 Nov 25）。
- 真相：常驻 watchdog 一直活着（supervisord `[program:kb-watchdog]`）。
- 修：`--once` 拿锁失败时补一行 `alive(locked) <时间>` 到 stdout，于是 `watchdog.cron` 有输出 ⇔ 常驻活着。实测字段 0 → 1。

**五、`spawn→退→spawn` 震荡会导致 4 分钟迟到（已修）。**

- `kb-node.supervisord.conf` 是 `autorestart=true` 且未设 `exitcodes`；而 watchdog 锁被占时会 `exit 0`，supervisord 把它判为 `not expected` 并无条件重拉。
- 后果：2026-12-10 19:54 实测连续 spawn 7 次、耗时 4 分钟才进 RUNNING；`logs/kb-node.supervisord.log` 涨到 1.1MB。
- 修：常驻模式锁被占**不退出，退避 30s 等待接管**（`--once` 仍立即退出并打 alive）。未改 `supervisord.conf`，以免真崩溃时失去自愈。

**六、激活后的自愈链是完整的，只差一次点火。**

```
实例重启 → 一切归零
   ↓ 外部相位跑一次 activate
activate → setsid 拉起 supervisord（配置在持久盘 /home/user）
   ↓
supervisord → 常驻 kb-watchdog（60s 巡检：crontab 重装 / cron 拉起 / 台账补跑）
   ↓
持续自愈，直到下次重启
```

瓶颈始终是「点火那一刻」。容器内无合法自启钩子，所以空窗上限由外部触点频率决定（现约 20 分钟）。

## 相位独立记录 `phases/<src>.json`

原有 `heartbeat.json` 是各相位轮流覆写的单文件——后写覆盖前写，导致「某个相位是否长期缺席」无法从仓库判断（2026-12-10 15:43–16:25 那次 40 分钟断档就是靠断档者自己写在 note 里才被知道）。

因此新增 `phases/<src>.json`：**每个相位只写自己的文件，互不覆盖**。任何时刻打开 `phases/` 就能看到每个相位最后活跃时刻、实测 lag 与本轮动作。`heartbeat.json` 保留原格式不动（兼容现有工作流与各相位提示词）。

注：相位名无法从环境自动识别（`DOUBAO_OFFICE_LOG_ID` / `ANSWER_MESSAGE_ID` 每次运行都变，`_FAAS_FUNC_NAME` 所有任务共用），因此 `activate` 台账里的 `phase` 需调用方显式传 `KB_PHASE`；不传则老实记为 `unknown`，不造假名。
