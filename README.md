# 鄂尔多斯 · 再走一条街

**One More Block　/　城市烟火版**　·　1920 × 1080　·　20 秒横屏短片　·　120 BPM 蒙英说唱

东胜的早点铺里，一位大爷把凳子往旁边挪了挪，给陌生人让座。夜里，烧烤摊又来了新客人。这回，轮到“我”把凳子让出来。

## 获取完整工程

在 [Releases](https://github.com/Mengyang1122/ordos-one-more-block/releases) 打开 **v1.0.0**，从 **Assets** 下载 `ordos-one-more-block.zip`（351 MiB）。仓库首页的 **Code → Download ZIP** 只打包当前代码目录。

| 想看什么 | 解压后打开 |
| --- | --- |
| 20 秒横屏样片 | `film/ordos-60fps.mp4` 和 `film/ordos-30fps.mp4` |
| 16 个镜头总览 | `film/storyboard.jpg` |
| 56 秒完整配乐、歌词和字幕 | `music/`、`captions/` |
| 人声与伴奏分轨 | `audio/` |
| 原图、分镜提示词及深度图 | `art/`、`layers/` |
| 混音、相机轨迹与渲染代码 | `project.py`、`src/` |

## 镜头路线

从清晨的烧麦和奶茶，到康巴什图书馆和鄂尔多斯博物馆。夕阳落下，镜头穿过东胜 1980 老街的炭火和人群，最后停在乌兰木伦湖的音乐喷泉。样片使用歌曲的前 20 秒，让座的故事在完整歌曲里收尾。

## 校验与复现

解压后在项目根目录运行 `python3 project.py verify`，可核对 93 个文件。重建音频、字幕与视频的步骤见包内的 `README.md`。

音乐和画面使用了生成式工具。街景与建筑参考实景创作，人物及餐馆为虚构场景。采样来源见 `audio/samples/SOURCES.txt`。
