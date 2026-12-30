# 早睡比赛

朋友之间的早睡比赛网页。每人每晚记录入睡和起床时间，自动计分、排名，并发放称号和徽章。

网址：https://earlysleep.cc.cd

## 文件

- `worker.js`：线上运行的完整程序，包含网页和数据接口，部署在 Cloudflare Workers。
- `index.html`：网页部分的源文件，内容已包含在 `worker.js` 中。
- `早睡比赛.apk`：安卓安装包，需要安卓 10 及以上。点开文件后，选择下载按钮即可保存。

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

## 历史分数

登录后可查看本人近一周至近一年的分数，包括比赛日期以外的记录。该分数仅本人可见，不计入排行榜。

## 一对一 PK

登录后可选择任意一名参赛者，生成双方的对比图。对比仅使用比赛日期内的记录。

## 数据可见范围

每个人登录后可以看到自己的全部记录。他人的记录仅在比赛日期内可见。未设置比赛日期时，所有记录均公开。

## 语言

网页有中文、英文、法文三种语言，可在右上角切换。首次打开时按浏览器语言选择。网址后加 `?lang=zh`、`?lang=en` 或 `?lang=fr` 可直接打开对应语言。

## 自建比赛

除公开比赛外，任何人都可以创建自己的比赛，设定名称和起止日期，并用邀请链接或邀请码邀请朋友。只有成员能查看比赛内容，其他人仅能看到名称、日期和人数。

账号在所有比赛中通用，睡眠记录只需录入一次。成员、排名、剔除记录和发起人权限按比赛分开。开始日期最早为创建前 7 天，单个比赛最长一年。删除比赛不影响成员的账号和睡眠记录。

## 安卓 App

安卓 App 打开的是同一个网页。在安卓 14 及以上的手机上，可以从系统的“健康数据共享”读取睡眠记录并填入表格。读取前需本人授权，填入的时间可以手动修改，保存后才会提交。

## 点击量

点击量由 GoatCounter 统计，包括设备、系统、屏幕大小和地区，不含昵称和睡眠记录。发起人登录后的访问不计入。

---

# Early Sleep Contest

A bedtime contest page for friends. Each person logs when they fell asleep and got up. The page scores each night, ranks everyone, and awards titles and badges. The page is available in Chinese, English and French.

Website: https://earlysleep.cc.cd

## Files

- `worker.js`: the full program running online, with both the page and the data API. Deployed on Cloudflare Workers.
- `index.html`: the source of the page. Its content is already included in `worker.js`.
- `早睡比赛.apk`: the Android app, for Android 10 or later. Open the file and use the download button to save it.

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

## Past scores

After signing in, you can see your own scores for the past week up to the past year, including nights outside the contest dates. Only you can see them, and they do not affect the ranking.

## One on one

After signing in, you can pick any participant and generate a comparison image of the two of you. Only nights within the contest dates are used.

## Who can see what

After signing in, you can see all of your own records. Other people's records are visible only within the contest dates. If no contest dates are set, all records are public.

## Languages

The page comes in Chinese, English and French. Switch at the top right. On the first visit it follows the browser language. Add `?lang=zh`, `?lang=en` or `?lang=fr` to the address to open a given language directly.

## Private contests

Besides the public contest, anyone can create their own. Set a name and dates, then invite friends with a link or a code. Only members can see what is inside. Others see only the name, the dates and the number of members.

One account works in every contest, and sleep is logged only once. Members, rankings, excluded nights and organizer rights are separate for each contest. A contest can start at most 7 days before it was created and last up to one year. Deleting a contest does not affect accounts or sleep records.

## Android app

The Android app opens the same page. On Android 14 or later, it can read sleep data from Health Connect and fill in the form. The user must grant permission first. The times can be changed by hand and are submitted only after saving.

## Visit counts

Visits are counted with GoatCounter, including device, system, screen size and region. Nicknames and sleep records are not sent. Visits by the signed-in organizer are not counted.

---

# Défi dodo

Une page de défi entre amis pour se coucher plus tôt. Chaque personne note l’heure où elle s’est endormie et celle du lever. La page calcule les points de chaque nuit, établit le classement et attribue des titres et des badges. Elle est offerte en chinois, en anglais et en français.

Site : https://earlysleep.cc.cd

## Fichiers

- `worker.js` : le programme complet en ligne, avec la page et l’API de données. Il est déployé sur Cloudflare Workers.
- `index.html` : la source de la page. Son contenu est déjà inclus dans `worker.js`.
- `早睡比赛.apk` : l’application Android, pour Android 10 ou plus récent. Ouvrez le fichier, puis utilisez le bouton de téléchargement.

Les membres et les données de sommeil sont conservés dans une base de données Cloudflare D1, et non dans ce dépôt.

## Redéploiement

1. Créez une base de données D1 dans Cloudflare.
2. Créez un Worker, collez-y tout le contenu de `worker.js`, puis déployez-le.
3. Sous Bindings, ajoutez la base de données avec le nom de variable `DB`. Les tables sont créées automatiquement.
4. Sous Domains, associez votre domaine.
5. Ouvrez la page et inscrivez-vous. La première personne inscrite organise le défi.

## Pointage

Les points dépendent de l’heure où chaque personne s’endort, à son heure locale.

| Heure du dodo | Points |
| --- | --- |
| 23:00 ou avant | +3 |
| 23:01 à 23:30 | +2 |
| 23:31 à 23:59 | +1 |
| 0:00 à 0:30 | 0 |
| 0:31 à 1:00 | -1 |
| 1:01 à 1:30 | -2 |
| Après 1:30 | -3 |

Si une nuit compte deux périodes de sommeil, la première fixe le score. Un total d’au moins 7 h 30 de sommeil donne 1 point de plus. Le temps d’éveil pendant la nuit n’est pas compté comme du sommeil.

## Scores passés

Une fois connecté, vous pouvez voir vos propres scores, de la dernière semaine à la dernière année, y compris les nuits hors des dates du défi. Vous seul les voyez, et ils n’ont aucun effet sur le classement.

## Duel à deux

Une fois connecté, vous pouvez choisir une autre personne et créer une image qui vous compare. Seules les nuits comprises dans les dates du défi sont utilisées.

## Qui voit quoi

Une fois connecté, vous voyez toutes vos propres données. Celles des autres ne sont visibles que pour les dates du défi. Si aucune date n’est fixée, toutes les données sont publiques.

## Langues

La page existe en chinois, en anglais et en français. Le choix se fait en haut à droite. À la première visite, elle suit la langue du navigateur. Ajoutez `?lang=zh`, `?lang=en` ou `?lang=fr` à l’adresse pour ouvrir directement une langue.

## Défis privés

En plus du défi public, chacun peut créer le sien. Choisissez un nom et des dates, puis invitez des amis avec un lien ou un code. Seuls les membres voient le contenu. Les autres voient seulement le nom, les dates et le nombre de membres.

Un même compte sert dans tous les défis, et le sommeil n’est noté qu’une fois. Les membres, le classement, les nuits exclues et les droits d’organisation sont propres à chaque défi. Un défi peut commencer au plus 7 jours avant sa création et durer jusqu’à un an. Supprimer un défi ne change ni les comptes ni les notes de sommeil.

## Application Android

L’application Android ouvre la même page. Sous Android 14 ou plus récent, elle peut lire les données de sommeil de Health Connect et remplir le formulaire. L’utilisateur doit d’abord donner son autorisation. Les heures peuvent être modifiées à la main et ne sont envoyées qu’après l’enregistrement.

## Nombre de visites

Les visites sont comptées avec GoatCounter, y compris l’appareil, le système, la taille de l’écran et la région. Les pseudos et les données de sommeil ne sont pas transmis. Les visites de la personne qui organise le défi ne sont pas comptées lorsqu’elle est connectée.
