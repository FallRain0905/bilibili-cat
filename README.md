# bilibili-cat

一个本地使用的 Bilibili 音频导入小工具。它基于 `yt-dlp + ffmpeg`，可以把 BV 号或 Bilibili 视频链接里的音频提取为 `mp3/m4a/opus/flac/wav` 文件。

适用场景：

- 自己整理 B 站公开视频里的音频内容。
- 一次输入多个 BV 号批量下载。
- 对多分集视频只下载指定选集。
- 按分类把音频放到指定文件夹，例如 `downloads/rock/`。

## 文件说明

这个文件夹至少需要这两个脚本：

```text
bilibili-cat/
  bili-audio-gui.mjs
  download-bili-audio.mjs
```

直接把整个 `bilibili-cat` 文件夹压缩发给朋友即可。两个脚本建议放在同一个目录。

## 安装依赖

需要先安装：

- Node.js
- yt-dlp
- ffmpeg

Windows 推荐：

```powershell
python -m pip install -U yt-dlp
winget install Gyan.FFmpeg
```

安装后重新打开终端，检查：

```powershell
node -v
yt-dlp --version
ffmpeg -version
```

如果 `ffmpeg` 安装了但命令找不到，可以在 GUI 里填写 `FFmpeg 目录`，例如：

```text
C:\Program Files\ffmpeg\bin
```

## GUI 使用

在 `bilibili-cat` 文件夹里打开 PowerShell：

```powershell
node .\bili-audio-gui.mjs
```

或者：

```powershell
npm run gui
```

浏览器会打开：

```text
http://127.0.0.1:3188
```

在输入框里一行一个 BV 号或链接：

```text
BV1BB4y1k7o1
https://www.bilibili.com/video/BVxxxxxxxxxx
```

常用设置：

- `分类`：输出的一级文件夹名，例如 `rock`、`cover`、`course`。
- `音频源目录`：下载保存位置，默认 `music-source`。
- `仅分类文件夹`：勾选后，所有文件直接放到 `music-source/分类/`。
- `下载分集/合集`：多 P 视频或合集需要勾选。
- `选集范围`：只下载指定分集，例如 `1-5` 或 `1,3,8-12`。
- `生成音乐馆 songs.json`：这是给 Halo 音乐馆项目用的，普通下载不要勾选。

## 命令行使用

下载单个视频音频：

```powershell
node .\download-bili-audio.mjs --bv BV1BB4y1k7o1 --output .\music-source --category cover
```

直接放到一个分类文件夹：

```powershell
node .\download-bili-audio.mjs --bv BV1BB4y1k7o1 --output .\music-source --category rock --flat-category
```

批量下载：新建 `bili-list.txt`：

```text
BV1BB4y1k7o1
https://www.bilibili.com/video/BVxxxxxxxxxx
```

然后运行：

```powershell
node .\download-bili-audio.mjs --input .\bili-list.txt --output .\music-source --category cover --flat-category
```

## 多分集/选集下载

下载整个多分集视频：

```powershell
node .\download-bili-audio.mjs --url https://www.bilibili.com/video/BVxxxxxxxxxx --playlist --output .\music-source --category course
```

只下载指定分集：

```powershell
node .\download-bili-audio.mjs --url https://www.bilibili.com/video/BVxxxxxxxxxx --playlist --playlist-items 1,3,8-12 --output .\music-source --category course
```

选集范围示例：

```text
1-5       下载第 1 到 5 集
1,3,8-12  下载第 1 集、第 3 集、第 8 到 12 集
2:20:2    下载第 2 到 20 集，每隔 2 集下载一个
```

## 登录 Cookies

部分视频可能需要登录状态。可以在 GUI 里填写：

```text
edge
```

或命令行：

```powershell
node .\download-bili-audio.mjs --bv BVxxxxxxxxxx --cookies-from-browser edge --output .\music-source --category bili
```

也可以使用 cookies 文件：

```powershell
node .\download-bili-audio.mjs --bv BVxxxxxxxxxx --cookies .\cookies.txt --output .\music-source --category bili
```

## 常见问题

### ffmpeg was not found

说明系统找不到 `ffmpeg`。先安装：

```powershell
winget install Gyan.FFmpeg
```

然后关闭终端重新打开，再检查：

```powershell
ffmpeg -version
```

### 下载速度慢或连接失败

可以在 GUI 的 `代理` 里填写本地代理，例如：

```text
http://127.0.0.1:7890
```

命令行：

```powershell
node .\download-bili-audio.mjs --bv BVxxxxxxxxxx --proxy http://127.0.0.1:7890 --output .\music-source --category bili
```

### 不想覆盖已经下载过的文件

默认不会覆盖已有文件。如果要强制重新下载，GUI 勾选 `覆盖已有文件`，或命令行加：

```powershell
--overwrite
```

### 生成 songs.json 报错

`生成音乐馆 songs.json` 是给我个人网站音乐馆项目用的。普通分享版只有两个脚本，没有 `generate-music-library.mjs`，所以不要勾选这个选项。
