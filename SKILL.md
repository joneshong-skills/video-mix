---
name: video-mix
description: "video, mix, picture, side, pip, watermark, chroma, 子母畫面, 雙畫面, 左右並排, 浮水印。剪接合併用 /video-edit，格式轉換與壓縮用 /video-core，音軌處理用 /video-audio，不確定用 /prompt-router"
version: 1.0.0
tools: Bash, Read, Write
---

# Video Mix — 影片合成配方

ffmpeg `filter_complex` 直接執行，不依賴 video-ops lib。輸出至 `~/workshop/outputs/video-mix/`。

## Agent Delegation

所有合成任務委派 `media` agent（Haiku, maxTurns=10）。

```
Main context（釐清參數、確認路徑）
  └─ Task(subagent_type: media, prompt: "用以下 ffmpeg 命令合成… 輸出至 ~/workshop/outputs/video-mix/")
       └─ 回傳：輸出路徑、實際執行命令
```

批次合成（多對影片）：每對獨立啟 media agent，`run_in_background: true` 並行。

---

## 一、子母畫面 PiP（Picture-in-Picture）

主畫面全尺寸，子畫面縮小後疊在角落。

```bash
ffmpeg -i main.mp4 -i pip.mp4 \
  -filter_complex "[1:v]scale=iw/4:ih/4[pip]; [0:v][pip]overlay=W-w-20:H-h-20" \
  -c:a copy output_pip.mp4
```

**參數說明**

| 參數 | 說明 |
|------|------|
| `scale=iw/4:ih/4` | 子畫面縮為原始的 1/4（可改 1/3、1/5） |
| `overlay=W-w-20:H-h-20` | 右下角距邊 20px（`W/H`=主畫面、`w/h`=子畫面） |
| 位置常用公式 | 左上 `10:10`、右上 `W-w-10:10`、左下 `10:H-h-10`、置中 `(W-w)/2:(H-h)/2` |
| `-c:a copy` | 沿用主畫面音軌，不重編碼 |

**只取某段時間加 PiP**

```bash
ffmpeg -i main.mp4 -i pip.mp4 \
  -filter_complex "[1:v]scale=iw/4:ih/4[pip]; [0:v][pip]overlay=W-w-20:H-h-20:enable='between(t,5,15)'" \
  -c:a copy output_pip.mp4
```
`enable='between(t,5,15)'`：PiP 只在第 5–15 秒出現。

---

## 二、雙畫面對比（Side-by-Side）

### 左右並排（hstack）

兩支影片必須高度相同，否則先 scale 對齊。

```bash
ffmpeg -i left.mp4 -i right.mp4 \
  -filter_complex "[0:v][1:v]hstack=inputs=2" \
  -c:a copy output_sbs.mp4
```

**高度不同時先對齊**

```bash
ffmpeg -i left.mp4 -i right.mp4 \
  -filter_complex \
    "[0:v]scale=-1:720[l]; [1:v]scale=-1:720[r]; [l][r]hstack=inputs=2" \
  -c:a copy output_sbs.mp4
```
`scale=-1:720`：高度鎖 720px，寬度自動等比。

### 上下堆疊（vstack）

```bash
ffmpeg -i top.mp4 -i bottom.mp4 \
  -filter_complex "[0:v][1:v]vstack=inputs=2" \
  -c:a copy output_vstack.mp4
```

### 三格並排

```bash
ffmpeg -i a.mp4 -i b.mp4 -i c.mp4 \
  -filter_complex "[0:v][1:v][2:v]hstack=inputs=3" \
  output_3way.mp4
```

---

## 三、浮水印（Watermark）

### 圖片浮水印

```bash
ffmpeg -i video.mp4 -i watermark.png \
  -filter_complex "[1:v]scale=150:-1[wm]; [0:v][wm]overlay=W-w-20:20" \
  -c:a copy output_wm.mp4
```

**參數說明**

| 參數 | 說明 |
|------|------|
| `scale=150:-1` | 浮水印寬 150px，高自動等比（可調） |
| `overlay=W-w-20:20` | 右上角，距右邊 20px、距頂 20px |
| PNG 透明 | ffmpeg 自動保留 alpha 通道，無需額外設定 |

**控制透明度（alpha blend）**

```bash
ffmpeg -i video.mp4 -i watermark.png \
  -filter_complex "[1:v]scale=150:-1,format=rgba,colorchannelmixer=aa=0.5[wm]; [0:v][wm]overlay=W-w-20:20" \
  -c:a copy output_wm.mp4
```
`colorchannelmixer=aa=0.5`：浮水印透明度 50%（0.0–1.0）。

### 文字浮水印（drawtext）

```bash
ffmpeg -i video.mp4 \
  -vf "drawtext=text='CONFIDENTIAL':fontsize=48:fontcolor=white@0.5:x=W-tw-20:y=H-th-20" \
  -c:a copy output_text.mp4
```

**常用 drawtext 參數**

| 參數 | 說明 |
|------|------|
| `text='...'` | 文字內容（含空格需用單引號） |
| `fontfile=/path/font.ttf` | 自訂字型（預設系統字型） |
| `fontsize=48` | 字型大小 |
| `fontcolor=white@0.5` | 顏色@透明度（0.0–1.0） |
| `x=W-tw-20:y=H-th-20` | 右下角（`tw/th`=文字寬高） |
| `x=(W-tw)/2:y=(H-th)/2` | 置中 |
| `box=1:boxcolor=black@0.3:boxborderw=10` | 加背景框 |

**時間碼浮水印**

```bash
ffmpeg -i video.mp4 \
  -vf "drawtext=text='%{pts\\:hms}':fontsize=36:fontcolor=yellow:x=10:y=10" \
  -c:a copy output_timecode.mp4
```

---

## 四、去背合成（Chroma Key / Green Screen）

主體影片（綠幕）去背後疊在新背景上。

### 基本 chromakey

```bash
ffmpeg -i background.mp4 -i foreground_greenscreen.mp4 \
  -filter_complex \
    "[1:v]chromakey=0x00FF00:0.1:0.2[fg]; [0:v][fg]overlay" \
  -c:a copy output_keyed.mp4
```

**chromakey 三個參數**

| 參數 | 說明 | 建議值 |
|------|------|--------|
| `color` | 要去除的顏色（hex） | `0x00FF00`=綠、`0x0000FF`=藍 |
| `similarity` | 顏色相似度容差（0–1） | 0.05–0.15（值越大去除越多） |
| `blend` | 邊緣柔化程度（0–1） | 0.1–0.3 |

**藍幕（Blue Screen）版本**

```bash
ffmpeg -i background.mp4 -i foreground_bluescreen.mp4 \
  -filter_complex \
    "[1:v]chromakey=0x0000FF:0.1:0.2[fg]; [0:v][fg]overlay" \
  -c:a copy output_keyed.mp4
```

### colorkey（顏色更均勻時效果較好）

```bash
ffmpeg -i background.mp4 -i foreground.mp4 \
  -filter_complex \
    "[1:v]colorkey=0x00FF00:0.15:0.1[fg]; [0:v][fg]overlay" \
  -c:a copy output_keyed.mp4
```

`chromakey` 在半透明邊緣較自然；`colorkey` 在顏色均勻的純色背景效果更乾淨，擇一使用。

### 靜態背景圖 + 去背影片

```bash
ffmpeg -loop 1 -i background.jpg -i foreground_greenscreen.mp4 \
  -filter_complex \
    "[1:v]chromakey=0x00FF00:0.1:0.2[fg]; [0:v][fg]overlay=shortest=1" \
  -t $(ffprobe -v quiet -show_entries format=duration -of csv=p=0 foreground_greenscreen.mp4) \
  output_keyed.mp4
```
`-loop 1`：靜態圖無限循環；`shortest=1`：輸出長度以前景影片為準。

---

## 五、組合技：PiP + 浮水印一次完成

```bash
ffmpeg -i main.mp4 -i pip.mp4 -i watermark.png \
  -filter_complex \
    "[1:v]scale=iw/4:ih/4[pip]; \
     [0:v][pip]overlay=W-w-20:H-h-20[v1]; \
     [2:v]scale=120:-1,format=rgba,colorchannelmixer=aa=0.4[wm]; \
     [v1][wm]overlay=20:20" \
  -c:a copy output_combined.mp4
```

---

## 輸出命名慣例

```
~/workshop/outputs/video-mix/{YYYY-MM-DD-HHMMSS}-{op}.mp4
```

範例：`2026-06-06-143022-pip.mp4`、`2026-06-06-143500-sbs.mp4`

---

## 常見問題排查

| 症狀 | 原因 | 解法 |
|------|------|------|
| `Filtergraph` syntax error | filter_complex 逗號/分號錯位 | 用 `\` 換行拆開，逐段確認 |
| 子畫面位置偏移 | 主畫面未偵測到正確 W/H | 加 `-vf scale=1920:1080` 先固定解析度 |
| 去背殘留綠色邊緣 | similarity 太低 | 調高 similarity（0.15–0.25）並增加 blend（0.2–0.3） |
| hstack 高度不對齊 | 兩影片解析度不同 | 先 `scale=-1:720` 對齊高度 |
| 輸出無音訊 | 前景無音軌 | 改用主畫面音軌：`-map 0:a` |
