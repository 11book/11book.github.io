# github-pages（发布仓）

GitHub Pages 发布目录，对应远程仓库 `11book/11book.github.io`，对外域名 `https://11book.github.io`。

## 这仓的特殊性（唯一例外）

- 它是 `30-projects` 下的独立工程仓，**remote 直接是 GitHub**，本地 `60-git/repos` 里**不建裸库**。
- 备份靠两处：GitHub 远端 + `70-backups` 的定期 tar 快照。
- 认证：`~/.ssh/id_ed25519_baize_pages`（Deploy Key，勾选可写），`~/.ssh/config` 已把 `github.com` 绑到这把钥匙。
- 目录来源：原 `~/Documents/github-sites/tools` 已废弃，禁止再往 `~/Documents` 写任何东西。

## 目录与线上地址

| 线上路径 | 本地文件 | 来源专题 |
|---|---|---|
| `/kids-showcase/zodiac-show.html` | `kids-showcase/zodiac-show.html` | 022 十二生肖大拜年·配音版（老链接） |
| `/kids-showcase/zodiac-show-voice.html` | `kids-showcase/zodiac-show-voice.html` | 022 十二生肖大拜年·配音版 |
| `/kids-showcase/zodiac-show-animation.html` | `kids-showcase/zodiac-show-animation.html` | 022 十二生肖大拜年·纯动画版 |
| `/kids-showcase/rehearsal.html` | `kids-showcase/rehearsal.html` | 022 十二生肖送祝福·排练动画（历史稿） |
| `/neon-store/` | `neon-store/index.html` | 022 neon-store 首页 |
| `/neon-store/v2.html` | `neon-store/v2.html` | 022 neon-store v2 |

约定：**源稿只改不发布**（`22-topics/022-前端架构师/outputs/`），本目录是上线副本，文件名以线上为准。

## 发布方式

两种，效果一致：

1. 触发 `baize_github` skill：说「上传html <路径>」或「发布到github <路径>」。
   skill 会：校验 → 扫描敏感信息 → 复制到本仓 → 只 add 本次文件 → 先对齐远端 → commit → push → 给出访问链接。
2. 手工：

```bash
cd ~/work/30-projects/github-pages
git fetch origin main && git merge --ff-only origin/main
git add -- kids-showcase/xxx.html      # 只加要发布的文件，禁止 git add .
git commit -m "update: xxx"
git push origin HEAD:main
```

## 禁止事项

- 禁止 `git add .` / `git add -A`：本仓会同时被别人写，一把梭会带上无关文件。
- 禁止把大体积音频、视频原件直接塞进来（走 `40-media`，只在站点需要时放压缩后的副本）。
- 禁止在 `~/Documents` 下重建同名目录。
