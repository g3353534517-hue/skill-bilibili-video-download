# Bilibili Video Downloader / B站视频下载器

![分类](https://img.shields.io/badge/分类-媒体-green)

## 项目简介

从 Bilibili 下载视频并通过飞书或 GitHub 交付给用户。支持高清视频下载，自动处理版权限制。

## 功能特性

- Bilibili Video Download
- Important Rules
- Feishu App Credentials
- Download Method (do NOT use yt-dlp — returns 412)
- Step 1: Load cookies
- Step 2: Get video info via API
- Extract BV number from URL, then:
- Step 3: Get video/audio URLs
- Parse video_url and audio_url from response
- Step 4: Download video and audio separately
- Step 5: Merge with ffmpeg
- Step 6: Verify integrity
- Step 7: Deliver to user
- push a dummy file first, then:
- Give user: https://github.com/g3353534517-hue/asmr-temp/releases/tag/v1

## 使用示例

```python
import json
with open('/root/.config/bilibili/cookies.json') as f:
    cookies = json.load(f)
sessdata = next(c['value'] for c in cookies if c['name'] == 'SESSDATA')
bili_jct = next(c['value'] for c in cookies if c['name'] == 'bili_jict')
```

```python
import requests
headers = {
    'User-Agent': 'Mozilla/5.0 ...',
    'Referer': 'https://www.bilibili.com',
    'Cookie': f'SESSDATA={sessdata}; bili_jct={bili_jct}'
}
# Extract BV number from URL, then:
resp = requests.get(f'https://api.bilibili.com/x/web-interface/view?bvid={bvid}', headers=headers)
cid = resp.json()['data']['cid']
aid = resp.json()['data']['aid']
```

```python
resp = requests.get(f'https://api.bilibili.com/x/player/playurl?bvid={bvid}&cid={cid}&qn=80&fnver=0&fnval=16&fourk=1', headers=headers)
# Parse video_url and audio_url from response
```

## 文件结构

```
SKILL.md
```

## 许可证

MIT License

---

更多项目请访问：[github.com/g3353534517-hue?tab=repositories](https://github.com/g3353534517-hue?tab=repositories)
