# 音频 v1 清单（代码合成，零外部素材）

> 生产：`tools/synth_v1.py`（numpy/scipy 合成 → ffmpeg 编码），2026-12-01。口径：SPEC-09 §5 + SPEC-09-ADDENDUM-summer §A。
> **定位：v1 验证版（先验证后混音）**——验动机/签名/钉子方向，非最终混音。包体合计 **8.38 MB**。

## 《江风调》动机（本批落谱）
D 宫调式五声（D E F# A B），72 BPM，8 小节主句：D5–A4–B4–A4 | F#4–E4–D4 | E4–F#4–A4–B4 | A4–F#4–E4 | D5–A4–B4–D5–B4 | A4–F#4–E4 | F#4–E4–D4–E4 | D4（全音收束）。和弦进行首尾同为 D 和弦 → 循环接缝无和声跳变；渲染端另做 4 秒等功率回绕交叉。六条循环均为 A+B（变奏）+A' 结构（M-04 为 A+B 慢板）。

## 循环（OGG 112kbps，扬琴=Karplus-Strong 拨弦 / 钢琴=谐波衰减 / 竹笛=正弦+颤音+气声 / 八音盒=高次谐波快衰）
| 文件 | 时长 | 内容 |
|---|---|---|
| loops/M-02-theme-day.ogg | 80.0s | 主主题·昼 扬琴+钢琴应答+轻节奏 |
| loops/M-04-night.ogg | 80.0s | 夜 钢琴单声慢板（×1.5 时值） |
| loops/M-05-teahouse-day.ogg | 71.4s | 茶楼昼 扬琴独奏+切分+算盘轻响 |
| loops/M-07-riverside.ogg | 80.0s | 江边 竹笛独奏（带 ±30ms 人性化时值） |
| loops/M-13-after-reversal.ogg | 80.0s | 大反转后·日常 钢琴+八音盒 |
| loops/M-14-finale-full.ogg | 80.0s | 终章满配 四声部 |

## 环境音（OGG 64kbps，90s 同步循环；接线/换档参数见增补 §A.2：环境先行换档、BGM 滞后 0.5s）
| 文件 | 内容 |
|---|---|
| amb/AMB-BASE-river.ogg | 江水基底轨（全时段常开） |
| amb/AMB-SIG-morning.ogg | 晨签名：鸟鸣+开市远声 |
| amb/AMB-SIG-noon.ogg | 午签名：蝉鸣+市声 |
| amb/AMB-SIG-dusk.ogg | 暮签名：归鸦+江水近景 |
| amb/AMB-SIG-night.ogg | 夜签名：虫鸣+留白 |
| amb/AMB-RAIN.ogg | 雨层（序幕/汛夜，可单独开关） |
| amb/AMB-IN-night.ogg | 夜药铺室内 |
| amb/AMB-IN-tea.ogg | 茶楼底噪（无词人声+茶盏） |

## 音效钉子（WAV 无损，SPEC-09 §5.2 八原子 + S1 stinger）
sfx-abacus-stop（算盘停珠★命门）/ sfx-cough（老陈咳）/ sfx-door（门闩门帘）/ sfx-paper（纸声）/ sfx-bell（编钟单音）/ sfx-boil-1..5（沸腾音高组，RMS 与音高逐档递升已验）/ sfx-teacup（茶盏）/ sfx-waterdrop（江风滴水）/ stinger-tell（破绽走音拨弦，−45 音分）/ stinger-gold-hit（木鱼+风铃上四度）/ stinger-gold-miss（纸页合上）/ sfx-fragment-in（毛笔+远编钟）/ sfx-chapter-open（毛笔落纸）。

## 角色 blip（WAV，0.09s 单元，SPEC-09 §2.2 表 v1 落值）
大山 98Hz W1 / 钟伯 110 W1 / 老陈 123 W1+气声 / 顾先生 131 W2 / 江砚 147 W2 / 店主 165 W2 / 沈青梧 175 W2 / 柳如烟 196 W3 / 桂婆婆 208 W2 / 阿绫 262 W3 / 小满 294 W3。阶段 2 按表做逐字触发与音高抖动。

## 验收实测
全 42 文件 ffprobe/解码验：时长达标、RMS 0.022–0.235、峰值 ≤0.86、无静默坏件、无削波。验算日志见 `logs/synth-v1-run.log` 与生产日志。
