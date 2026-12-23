[**简体中文**](https://github.com/chengshu228/shucheng/blob/master/README.md)　|　[English](https://github.com/chengshu228/shucheng/blob/master/README.en.md)

# 学术个人网站模板 · Academic Pages

这是基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io) 的 Jekyll 学术网站模板副本，适合查看个人简介、论文、课程与文章如何分开维护。

**访问程术当前的个人网站** · [线上主页](https://chengshu228.github.io/) · [当前网站源码](https://github.com/chengshu228/chengshu228.github.io)

| 想修改的内容 | 从哪里开始 |
| --- | --- |
| 网站信息、作者与导航 | [站点配置](_config.yml) · [数据目录](_data/) |
| 首页与独立页面 | [首页](_pages/about.md) · [页面集合](_pages/) |
| 论文、教学和文章 | [论文](_publications/) · [课程](_teaching/) · [博客](_posts/) |
| 本地预览与复用 | [Ruby 依赖](Gemfile) · [许可证](LICENSE) |

## 使用模板

以下说明整理自 [Academic Pages](https://academicpages.github.io/) 的模板文档。

1. 注册 GitHub 并验证邮箱。在原模板仓库中选择 **Use this template**，将新仓库命名为 `用户名.github.io`。
2. 编辑站点配置、首页和内容集合。PDF、压缩包等附件放在 [files](files/) 下，访问路径为 `https://用户名.github.io/files/文件名`。
3. 在仓库设置的 Pages 页面查看部署状态。若已有 TSV 格式的论文与报告记录，可用 [markdown_generator](markdown_generator/) 中的笔记或 Python 脚本生成 Markdown。

## 本地预览

克隆仓库后，在安装了 Ruby 开发包、Bundler 和 Node.js 的环境中运行。以下安装命令适用于提供相应软件包的 Debian 或 Ubuntu 系统。

```bash
sudo apt install ruby-dev ruby-bundler nodejs
bundle install
jekyll serve -l -H localhost
```

打开 [本地站点](http://localhost:4000/)，修改文件后服务会重新生成页面。依赖安装失败时，应先核对 Ruby 版本与锁定依赖的兼容性。

## 维护、贡献与授权

模板问题可通过[上游问题区](https://github.com/academicpages/academicpages.github.io/issues/new/choose)反馈，样式问题可在[讨论区](https://github.com/academicpages/academicpages.github.io/discussions)交流。

[Stuart Geiger](https://github.com/staeiou) 从 [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) 派生了此模板，后来将其独立维护。原主题版权归 Michael Rose（2016）所有，采用 [MIT 许可证](LICENSE)。模板说明中列出的维护者为 [Robert Zupko](https://github.com/rjzupkoii)。

若计划向上游提交修复，请按 [Fork 指南](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)建立副本，以便[同步上游](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)。定制后的配置和正文可能产生合并冲突，建议先保存 YAML 与 Markdown 文件，再检查差异或手动应用所需补丁。
