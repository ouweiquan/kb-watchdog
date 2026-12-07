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
