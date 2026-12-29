# 早睡比赛

朋友之间的早睡比赛网页。每人每晚记录入睡和起床时间，自动计分、排名，并发放称号和徽章。

网址：https://earlysleep.cc.cd

## 文件

- `worker.js`：线上运行的完整程序，包含网页和数据接口，部署在 Cloudflare Workers。
- `index.html`：网页部分的源文件，内容已包含在 `worker.js` 中。

成员和作息记录保存在 Cloudflare D1 数据库中，不在本仓库内。

## 重新部署

1. 在 Cloudflare 新建 D1 数据库。
2. 新建 Worker，粘贴 `worker.js` 的全部内容并部署。
3. 在 Worker 的 Bindings 中添加该数据库，变量名为 `DB`。数据表会自动建立。
4. 在 Worker 的 Domains 中绑定域名。
5. 打开网页注册。第一个注册的人为发起人。

## 计分规则

按各自当地的入睡时间计分。

| 入睡时间 | 得分 |
| --- | --- |
| 23:00 及以前 | +3 |
| 23:01 到 23:30 | +2 |
| 23:31 到 23:59 | +1 |
| 0:00 到 0:30 | 0 |
| 0:31 到 1:00 | -1 |
| 1:01 到 1:30 | -2 |
| 1:30 以后 | -3 |

一晚分两段睡时，按第一段的入睡时间计分。两段合计睡够 7.5 小时，额外加 1 分，夜醒时间不计入睡眠时长。

## 数据可见范围

每个人登录后可以看到自己的全部记录。他人的记录仅在比赛日期内可见。未设置比赛日期时，所有记录均公开。

---

# Early Sleep Contest

A bedtime contest page for friends. Each person logs when they fell asleep and got up. The page scores each night, ranks everyone, and awards titles and badges. The page itself is in Chinese.

Website: https://earlysleep.cc.cd

## Files

- `worker.js`: the full program running online, with both the page and the data API. Deployed on Cloudflare Workers.
- `index.html`: the source of the page. Its content is already included in `worker.js`.

Members and sleep records are stored in a Cloudflare D1 database, not in this repository.

## Redeploying

1. Create a D1 database in Cloudflare.
2. Create a Worker, paste in all of `worker.js`, and deploy it.
3. Under Bindings, add the database with the variable name `DB`. The tables are created automatically.
4. Under Domains, connect your domain.
5. Open the page and sign up. The first person to sign up becomes the organizer.

## Scoring

Scores are based on the time each person fell asleep, in their own local time.

| Fell asleep | Points |
| --- | --- |
| 23:00 or earlier | +3 |
| 23:01 to 23:30 | +2 |
| 23:31 to 23:59 | +1 |
| 0:00 to 0:30 | 0 |
| 0:31 to 1:00 | -1 |
| 1:01 to 1:30 | -2 |
| After 1:30 | -3 |

If a night has two sleep periods, the first one sets the score. Sleeping at least 7.5 hours in total earns 1 extra point. Time awake at night is not counted as sleep.

## Who can see what

After signing in, you can see all of your own records. Other people's records are visible only within the contest dates. If no contest dates are set, all records are public.
