# hxh-transcode
视频自动转 HLS（GitHub Actions + ffmpeg）。

- 每 10 分钟查一次 R2 收件夹 `inbox/`，有新片就转 720p HLS。
- 热层：R2 `video/<片名>/`，经 openbb.kdns.fr 播放；冷层：ImgBed（Telegram 频道）`hls/<片名>/`。
- 钥匙全部放在仓库 Secret，档案里没有任何钥匙或私人网址以外的东西。
