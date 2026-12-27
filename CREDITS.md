# 素材與授權

| 項目 | 來源 | 授權 | AI 生成 |
| --- | --- | --- | --- |
| 遊戲引擎 | [Godot 4.8](https://godotengine.org/license) | MIT | 否 |
| 中文字型（子集） | Noto Sans TC，Adobe / Google | SIL OFL 1.1，見 `OFL.txt` | 否 |
| 手繪風人物與髮型（`art/`） | PixAI 生成，本專案去背、拆層、改色 | 依 PixAI 條款使用 | 是 |
| 人物與裝備暫用圖形 | 本專案，由 Claude 以程式碼繪製 | 專案自有 | 是 |
| 大廳建築的室內背景（`art/rooms/`） | 用 ComfyUI＋[Z-Image-Turbo](https://github.com/Tongyi-MAI/Z-Image) 在自己的電腦生成，2026-12-26 | 模型為 Apache-2.0 | 是 |
| 戰鬥力與升級音效（`audio/sfx/` 的 `power_up`、`power_down`、`level_up`） | 本專案，由 Claude 以程式碼合成 | 專案自有 | 是 |
| 其他音效（`audio/sfx/`） | 用 [jsfxr](https://sfxr.me) 1.4.1（npm 官方套件）的內建類型產生，再由 ffmpeg 轉檔 | 工具為 Unlicense，成品可商用、免署名 | 否 |
| 大廳、劇情、雲嶼配樂（`audio/music/` 的 `hall`、`story`、`battle`） | [甘茶の音楽工房](https://amachamusic.chagasi.com/)，2026-12-25 下載，調整音量後轉檔，曲名見下表 | [利用規約](https://amachamusic.chagasi.com/terms.html)：可商用、免署名；不可單獨販售或轉發曲子 | 否 |
| 七張地圖配樂（`audio/music/map_*.ogg`） | 用 [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) turbo 在自己的電腦生成，2026-12-25，剪掉頭尾空白、調整音量後轉檔，曲名自取 | 模型為 MIT，官方說明生成的音樂可商用 | 是 |

## 配樂

| 檔案 | 曲名 | 用在哪裡 |
| --- | --- | --- |
| `hall.ogg` | [ハッピータイム](https://amachamusic.chagasi.com/music_happytime.html) | 大廳與各房間 |
| `story.ogg` | [ラブリーフラワー](https://amachamusic.chagasi.com/music_lovelyflower.html) | 任務板與劇情 |
| `battle.ogg` | [夏休みの探検](https://amachamusic.chagasi.com/music_natsuyasuminotanken.html) | 雲嶼 |
| `map_egypt.ogg` | 沉沙階塔的駱駝步（ACE-Step） | 沉沙階塔 |
| `map_rainforest.ogg` | 巨葉雨林的鼓聲（ACE-Step） | 巨葉雨林 |
| `map_city.ogg` | 天台巷的午後（ACE-Step） | 天台巷 |
| `map_mideast.ogg` | 風塔市集（ACE-Step） | 風塔市集 |
| `map_japan.ogg` | 湯煙小鎮的祭典（ACE-Step） | 湯煙小鎮 |
| `map_gutter.ogg` | 雨後水溝（ACE-Step） | 雨後水溝 |
| `map_cabinet.ogg` | 老木櫃的發條（ACE-Step） | 老木櫃 |
