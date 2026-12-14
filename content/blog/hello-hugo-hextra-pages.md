---
title: "从零搭一个博客：Hugo + Hextra + GitHub Pages"
date: 2026-12-15T00:45:00+08:00
draft: false
tags:
  - Hugo
  - GitHub Pages
  - 建站
authors:
  - name: xiaolong
    link: https://github.com/xiao-long-boy
---

这是这个博客的第一篇文章。与其空着，不如把建站过程本身写下来——包括中途踩的两个坑。

<!--more-->

## 为什么是这套组合

选型只考虑三件事：**免费、快、不折腾**。

| 方案 | 构建速度 | 成本 | 备注 |
| --- | --- | --- | --- |
| Hugo + Hextra + Pages | 全站秒级 | 0 元 | 单二进制，无 Node 依赖 |
| Hexo + NexT | 十秒级 | 0 元 | 依赖 npm，插件生态老 |
| Next.js 自建 | 几十秒 | 0 元起 | 灵活但维护成本高 |

Hugo 的构建速度是压倒性的：几百篇文章也是几秒出结果，本地 `hugo server` 改一行即时热更新，写长文的体验完全不同。

Hextra 则是一个足够克制但功能齐全的主题：自带全文搜索（FlexSearch）、深浅色切换、目录、代码复制、图片放大，还原生支持中文字体与 CJK 排版。

## 搭建过程

### 1. 安装 Hugo

macOS 上最省事的是 Homebrew：

```bash
brew install hugo
hugo version
```

如果官方的 release 只有 `.pkg`，可以直接解包取出二进制，不需要 sudo：

```bash
pkgutil --expand-full hugo.pkg out
cp out/Payload/hugo ~/.local/bin/hugo
```

### 2. 建站并挂上主题

仓库名要用 `<用户名>.github.io`，这样站点地址就是根域名：

```bash
hugo new site xiao-long-boy.github.io
cd xiao-long-boy.github.io
git init -b main
git submodule add https://github.com/imfing/hextra themes/hextra
```

主题用 submodule 而不是 Hugo Modules，好处是 **CI 里不需要装 Go**，checkout 时带 `submodules: recursive` 就够了。

### 3. 写配置

配置集中在 `hugo.yaml`。中文站有三个关键项：

```yaml
defaultContentLanguage: "zh-cn"
hasCJKLanguage: true          # 中文按字计算字数与阅读时长
params:
  search:
    flexsearch:
      tokenize: forward        # 中文分词，不设会搜不到
```

### 4. 交给 GitHub Actions 构建

`.github/workflows/pages.yml` 负责在每次 push 后构建并发布，本地不用装 Hugo 也能更新博客：

```yaml
- name: Build
  run: hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"
```

最后在仓库的 **Settings → Pages → Source** 里选择 **GitHub Actions**，推送一次就上线了。

## 踩到的两个坑

### 坑一：免费版 Pages 只能从 public 仓库发布

私有仓库要发 Pages 需要 GitHub Pro。博客本身是公开内容，所以仓库直接建成了 public，源码公开也没什么不可告人的。

### 坑二：git 的代理配置写死了旧端口

`~/.config/gh/hosts.yml` 之外，git 里还留着一条：

```bash
http.https://github.com.proxy = http://127.0.0.1:7897
```

代理软件换了端口之后，`git clone` 就会报 `Failed to connect to 127.0.0.1 port 7897`。因为 **git config 的优先级高于环境变量**，只 `export https_proxy` 是没用的，得单独改掉这条配置，或者在单次命令里覆盖：

```bash
git -c http.https://github.com.proxy=http://127.0.0.1:7890 clone <repo>
```

## 下一步

- 把散落在各处的笔记迁过来
- 给文章加标签页和 RSS 全文
- 用一个固定模板管理「踩坑记录」这个系列

写博客最大的敌人从来不是工具，而是"等我想好了再写"。所以这篇先发出去。
