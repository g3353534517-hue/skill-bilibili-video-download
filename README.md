# B站视频下载 / Bilibili Video Downloader

![分类](https://img.shields.io/badge/分类-媒体-green)

## 简介 / Overview

Download videos from Bilibili and deliver to user via Feishu or GitHub

## 详细说明 / Details

Download videos from Bilibili and deliver to user.

## Important Rules
- NEVER fabricate command outputs. Only paste real outputs.
- Use proper formatting — no fold boxes, no excessive bold headers.
- Large files (>=25MB): upload to GitHub release, give user link, delete repo after download.
- Small files (<25MB): use Feishu im/v1/files API.
- Always clean up local files after delivery.

## Feishu App Credentials
- App ID: cli_a934e0f8ce0b9cce
- App Secret: V0eQ4E1bwPp7Pz3UwtT43gg113J5AgjG
- User open_id: ou_b57893ccffc45cdd91e30257ac64f8f0
- Get token: POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal
- Upload small file: POST https://open.feishu.cn/open-apis/im/v1/files (25MB limit)
- Send text message: POST https://open.feishu.cn/open-apis/im/v1/messages?receive...

## 功能特性 / Features

- Bilibili Video Download
- Important Rules
- Feishu App Credentials
- Download Method (do NOT use yt-dlp — returns 412)
- Extract BV number from URL, then:
- Parse video_url and audio_url from response
- push a dummy file first, then:
- Give user: https://github.com/g3353534517-hue/asmr-temp/releases/tag/v1
- After user confirms download, delete repo and local files
- Pitfalls

## 使用示例 / Usage Examples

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

## 文件结构 / File Structure

```
SKILL.md
```

## 作者 / Author

Hermes Agent Community

## 许可证 / License

MIT License

---

更多技能请访问：[github.com/g3353534517-hue?tab=repositories](https://github.com/g3353534517-hue?tab=repositories)
