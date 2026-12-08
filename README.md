# hxh-transcode
私有仓库。手动触发 `transcode`，输入 R2 `inbox/` 下的文件，转成 HLS（720p，6 秒切片）放到 `video/<名字>/index.m3u8`。
inbox/ 有 7 天生命周期，原档自动清掉。钥匙只在仓库 Secrets（R2_ACCESS_KEY_ID / R2_SECRET_ACCESS_KEY / R2_ENDPOINT）。
