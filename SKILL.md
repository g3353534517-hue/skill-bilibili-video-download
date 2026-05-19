---
name: bilibili-video-download
description: Download videos from Bilibili and deliver to user via Feishu or GitHub
tags: [bilibili, video, download, feishu, github]
---

# Bilibili Video Download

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
- Send text message: POST https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id
- Drive upload (large file) does NOT work — returns 1061002 error. Use GitHub instead.

## Download Method (do NOT use yt-dlp — returns 412)

### Step 1: Load cookies
```python
import json
with open('/root/.config/bilibili/cookies.json') as f:
    cookies = json.load(f)
sessdata = next(c['value'] for c in cookies if c['name'] == 'SESSDATA')
bili_jct = next(c['value'] for c in cookies if c['name'] == 'bili_jict')
```

### Step 2: Get video info via API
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

### Step 3: Get video/audio URLs
```python
resp = requests.get(f'https://api.bilibili.com/x/player/playurl?bvid={bvid}&cid={cid}&qn=80&fnver=0&fnval=16&fourk=1', headers=headers)
# Parse video_url and audio_url from response
```

### Step 4: Download video and audio separately
Use `urllib.request` with large timeout (600s+). For large files, download in background and monitor file size.

### Step 5: Merge with ffmpeg
```bash
ffmpeg -i video.mp4 -i audio.m4a -c copy output.mp4
```
Use `-c copy` to avoid re-encoding (saves time and memory on 1.6GB RAM server).

### Step 6: Verify integrity
```bash
ffprobe -v error -show_entries format=duration,size -of default=noprint_wrappers=1 output.mp4
```
Check duration matches expected length.

### Step 7: Deliver to user
- If <25MB: upload via Feishu im/v1/files, then send file message
- If >=25MB: create GitHub release, upload, give link
```bash
gh repo create g3353534517-hue/asmr-temp --public
# push a dummy file first, then:
gh release create v1 output.mp4 -R g3353534517-hue/asmr-temp
# Give user: https://github.com/g3353534517-hue/asmr-temp/releases/tag/v1
# After user confirms download, delete repo and local files
```

### Step 8: Cleanup
```bash
rm -f /tmp/video.mp4 /tmp/audio.m4a /tmp/output.mp4
gh repo delete g3353534517-hue/asmr-temp --yes
```

## Pitfalls
- yt-dlp returns 412 on Bilibili — use requests API instead
- Video download may timeout for large files — use background download + monitor file size
- Feishu im/v1/files has 25MB limit — use GitHub for large files
- Feishu drive upload_all API returns error 1061002 — do not use it
- Server has only 1.6GB RAM — avoid re-encoding, always use -c copy
- Server has ~28GB free disk — be mindful of large downloads
- GitHub release requires at least one file in repo before creating release — push README first
