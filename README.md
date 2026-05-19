# Bilibili Video Download / B站视频下载器

![分类](https://img.shields.io/badge/分类-媒体-green)

## 项目简介

B站视频下载技能。支持普通视频、番剧、多P合集的下载。

## 核心特性

- Cookie认证：绕过412反爬限制
- requests方案：比yt-dlp更稳定
- 多P支持：自动下载分P内容
- 画质选择：支持多种清晰度

## 使用注意

- Cookie文件路径：`~/.config/bilibili/cookies.json` 和 `cookies.txt`
- requests库比yt-dlp更可靠（避免412错误）
- 大文件下载注意磁盘空间

## 文件结构

```
SKILL.md
_meta.json
scripts/bilibili_download.py
```

## 许可证

MIT License
