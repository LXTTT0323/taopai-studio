# 桃派工作室 · Taopai Studio

桃派工作室官方网站的可编辑源码。陪学生用 AI 亲手做一个能点开、能写进简历的项目，一直做到上线。

线上网站：https://taopai-studio.pages.dev/

这是当前已上线版本的独立静态网站，不依赖 ChatGPT，不需要安装前端框架，也不包含后台或数据库。

## 页面

| 文件 | 页面 |
| --- | --- |
| `index.html` | 首页 |
| `notes.html` | 课程笔记（100 天带你入门 AI） |
| `skills.html` | Skill · Agent 库 |
| `projects.html` | 项目库 |
| `guide-01.html` – `guide-03.html` | 三份项目指南 |
| `camp.html` | Builder 训练营 |
| `community.html` | 社群 · 关于我们（`#join` 是扫码加群） |
| `gallery/index.html` | 作品画廊（/gallery/） |
| `assets/` | 新版页面用到的图片和标志 |
| `images/` | 画廊用到的标志和旧截图 |

新版页面是纯静态 HTML，样式都写在各自页面里，右下角「加小助手」弹窗也在每个页面末尾。源稿在桃派的设计画布里，改完重新导出覆盖这些文件即可。

## 本地预览

克隆仓库，在仓库目录运行以下任一命令：

```sh
python -m http.server 4317 --bind 127.0.0.1
```

Windows 也可使用：

```powershell
py -m http.server 4317 --bind 127.0.0.1
```

浏览器打开 http://127.0.0.1:4317/ 。不需要构建步骤。

## 一起修改

- 有写入权限：创建分支，修改后提交 Pull Request，由负责人确认后合并。
- 没有写入权限：先 Fork，再提交 Pull Request；也可以通过 Issues 提建议。
- 只改文案：在 GitHub 打开 `index.html`，点击编辑按钮，提交修改或发起 Pull Request。
- 直接协作权限由仓库所有者在 Settings → Collaborators 中邀请，不是拿到链接就能直接修改主分支。

## 发布到正式网站

当前使用 Cloudflare Pages，项目名为 `taopai-studio`，生产分支为 `main`。

**本仓库尚未配置自动部署。Push 或合并 PR 不会自动更新线上网站。**

由具备 Cloudflare 发布权限的人，把下面这些文件复制到单独的发布目录（例如 `release`）：根目录下全部 `.html`、`assets/`、`gallery/`（含 `gallery/assets/`）、`images/`。

每次部署是整站快照：发布目录里缺少的文件，上线后就不存在了。发布前先确认仓库与线上一致。

然后运行：

```sh
npx wrangler pages deploy release --project-name taopai-studio --branch main
```

也可以在 Cloudflare Pages 控制台直接上传该发布目录。不要上传整个工作区、`.git`、本地配置或密钥；不要把 API 密钥或登录凭据写入任何网页文件。

## 联系方式

新版不再使用预约表单，访客统一在 `community.html#join` 扫码加小助手微信。页脚和画廊里留的是创始人公开邮箱。

## 修改时注意

- 招聘案例引用原岗位页面，不保证岗位持续开放或获得面试。
- 导师和机构名称不能被改成未经确认的官方合作或结果承诺。
- 保留手机端布局，以及系统“减少动态效果”设置的支持。
- 学员作品只放已征得本人同意的项目；状态（已上线 / 0.5）和链接改动时同步更新。
- 发布前检查各页面链接、手机端布局和右下角「加小助手」弹窗。
