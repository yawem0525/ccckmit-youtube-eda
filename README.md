# ccckmit YouTube EDA

@ccckmit 全部公開長影片（1,268 支）資料與 EDA 網站。

- 網站：https://yawem0525.github.io/ccckmit-youtube-eda/
- 資料：`data/ccckmit_videos_2026-12-23.csv`（擷取時間 2026-12-23 15:11–15:29 Asia/Taipei；欄位 video_id,title,publish_date,duration_sec,views,likes,comments,url；抓不到留空不猜，留空共 1,652 格）
- 蒐集程式：`collect_youtube_videos.py`

網站含 EDA 總覽、時間趨勢、排行榜（去重）、互動散佈、DEA 效率（CCR 投入導向，投入=片長，產出=觀看/按讚/留言）與資料表。
