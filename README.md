# FL-Label — 音乐分轨离散事件标注与预览工具

一个单文件、零依赖、参考 **FL Studio (Piano Roll / Playlist)** 显示与操作逻辑的网页端音乐分轨离散事件标注与预览工具。

🔗 **在线体验 (GitHub Pages)**：https://guajun.github.io/music-event-annotator/

## 核心特性

- **FL Studio 风格交互（Note → Label）**：
  - 左键点击/拖拽创建与移动事件块，拖拽左右边缘调整时长，右键点击或扫过快速删除
  - 支持画笔 (`P`)、连刷 (`B`)、框选 (`E` / `Ctrl+拖拽`)、切割 (`C`) 工具
  - 支持 `Alt` 临时关闭网格吸附、`Ctrl+B/D` 顺延复制、`Ctrl+Q` 对齐网格、`Ctrl+Z/Y` 撤销重做
- **音频播放与校验**：
  - 支持拖入本地音频（MP3/WAV/FLAC/OGG/M4A）及单轨独立 Stem 音频
  - 独立「音乐音量」与「提示音量」滑块、0.25x–1.5x 无缝变速播放、时间标尺右键设循环区
  - 支持 `F` 一键定位播放头、分轨事件提示音、节拍器 (`M`)、键盘 `1–9` 实时打点 (`R`)
  - 内置「✨ 示例工程」一键合成多轨音频与标注，打开网页即可体验
- **标准数据格式**：
  - 支持导入/导出 **JSON (`fl-label-v1`)**、**CSV**、**Audacity / MIR TSV (`.txt`)**
  - 详见 [FORMAT_SPEC.md](./FORMAT_SPEC.md) 与 JSON Schema [fl-label-v1.schema.json](./fl-label-v1.schema.json)
