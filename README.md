# github-pages（发布仓）

GitHub Pages 发布目录：本地真源在 `~/work/60-git/repos/github-pages.git`，GitHub 只是线上镜像。
对外域名 `https://11book.github.io`，远程仓库 `11book/11book.github.io`。

## 双轨结构（管理在本地，GitHub 只负责访问）

| 角色 | remote 名 | 地址 | 用途 |
|---|---|---|---|
| 真源 | `origin` | `git://127.0.0.1:9418/github-pages.git` | 日常提交、历史、恢复 |
| 镜像 | `publish` | `git@github.com:11book/11book.github.io.git` | 只用于对外链接、GitHub Pages 构建 |

- 认证：账号级 SSH key `~/.ssh/id_ed25519_baize_pages`（`~/.ssh/config` 已绑定 `github.com`），可复用于后续新建仓库。
- 备份：本地裸库 + `70-backups` 快照；GitHub 是第二份，不是主份。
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

1. 触发 `baize_github` skill：说「上传html <路径> 到 <子目录>」。
   skill 会：校验 → 扫敏感信息 → 复制 → 只 add 本次文件 → 对齐裸库 → commit → push origin → push publish → 给链接。
2. 手工（双推）：

```bash
cd ~/work/30-projects/github-pages
git fetch origin main && git merge --ff-only origin/main
git add -- kids-showcase/xxx.html      # 只加要发布的文件，禁止 git add .
git commit -m "update: xxx"
git push origin HEAD:main              # 本地真源
git push publish HEAD:main             # GitHub 镜像
```

## 禁止事项

- 禁止 `git add .` / `git add -A`。
- 禁止只推 GitHub 不推 origin（会造成真源与线上分叉）。
- 禁止把大体积音视频原件塞进来（走 `40-media`，站点只放压缩副本）。
- 禁止在 `~/Documents` 下重建同名目录。
