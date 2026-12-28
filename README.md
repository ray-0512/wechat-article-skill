# 公众号写作助手 | WeChat Article Skill

这套 Skill 把个人公众号的选题、资料核验、写稿、排版预览、封面构思和人工交付整理成一个可分步使用的流程。适合已经有选题、需要查资料的稿件，也适合只想检查现有稿件或预览排版的场景。

## 安装

先通过本页的 Code → Download ZIP 下载并解压仓库，或用 Git 克隆。然后在终端进入仓库目录，执行下面的命令，将 Skill 文件夹放进 Codex 的用户级 Skill 目录。也可以复制整个 `personal-wechat-workflow/` 到所用客户端支持的 Skill 目录。

```sh
mkdir -p "$HOME/.agents/skills"
cp -R ./personal-wechat-workflow "$HOME/.agents/skills/"
```

下次使用时，可在 Codex 中点选该 Skill，或输入 `$personal-wechat-workflow`。这是文档式 Skill，使用这些指引无需额外的运行库或账号。

## 用法

从选题开始时，说明读者、题材、语气，以及可使用的资料。例如：

> 用 $personal-wechat-workflow 写一篇给附近居民看的公众号文章。以虚构的社区图书角延长开放一小时为例，交付标题、摘要、正文和封面构图建议，并标注案例是虚构的。

已有正文时，可指定“只排版，保留正文和现有图片”。排版可手动完成，也可用客户端已有的本地工具生成 HTML 预览。使用热点、统计或访谈时，需要来源访问能力，或由作者提供原始材料。只有本地文档时，以能核实的内容为准。

## 人工发布

1. 自行登录公众号后台，新建图文。
2. 填写标题和摘要。粘贴格式化正文，或根据 Markdown 手动排版。
3. 上传封面和正文配图。确认授权、署名和图注，检查粘贴后有没有丢图或串行。
4. 发送手机预览，核对标点、链接、图片及深色模式下的可读性。确认后手动保存草稿和发布。

此 Skill 不自动登录、保存草稿或发布。最小版提供工作流说明，具体的 HTML 渲染能力取决于所用工具。公众号后台粘贴和手机预览以操作者亲自核对为准。

## 可选工具与致谢

感谢甲木（Jiamu）和摸鱼小李（Moyu Xiaoli）的 [gzh-design-skill](https://github.com/isjiamu/gzh-design-skill)。该项目是独立的可选排版工具，使用 [AGPL-3.0-or-later](https://github.com/isjiamu/gzh-design-skill/blob/main/LICENSE)。本候选版没有复制、改编或捆绑其代码、模板或素材。若以后引入上游改编内容，应保留版权信息和适用许可。
