# FL-Label 数据格式规范 (v1)

本文档规定 `FL-Label` 音乐分轨离散事件标注工具所支持的 **JSON / CSV / TSV (Audacity TXT)** 三种数据格式，可直接用于算法模型输出对接、数据校验与人工标注流转。

---

## 1. 完整工程 JSON 格式 (`fl-label-v1`) — 推荐主格式

- **标准 JSON Schema**：见同目录 [fl-label-v1.schema.json](./fl-label-v1.schema.json)（Draft 2020-12）
- **编码**：UTF-8
- **时间单位**：统一为**秒 (`seconds`, float)**，导出默认保留 4 位小数（0.1ms 精度）。

### 顶层字段

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `format` | `string` | 是 | `"fl-label-v1"` | 格式版本标识 |
| `audioFile` | `string` | 否 | `""` | 关联的音频文件名 |
| `duration` | `number` | 否 | — | 音频/工程总时长（秒，`>= 0`） |
| `bpm` | `number` | 否 | `120` | 曲速 BPM（`30 ~ 300`） |
| `offset` | `number` | 否 | `0` | 第一拍网格起始偏移（秒） |
| `tracks` | `Track[]` | 是 | — | 分轨配置数组（决定界面从上到下的轨道顺序） |
| `events` | `Event[]` | 是 | — | 离散事件数组（导出按 `start` 升序） |

### `Track` 对象

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `id` | `string` | 是 | — | 轨道唯一 ID（如 `"t1"`），被 `event.trackId` 引用 |
| `name` | `string` | 是 | — | 轨道显示名（如 `"Kick"`、`"Vocal"`） |
| `color` | `string` | 否 | 调色板循环 | 十六进制颜色 `#RRGGBB` |
| `defaultLabel` | `string` | 否 | `"event"` | 在该轨绘制事件时的默认标签 |
| `pitch` | `number` | 否 | 预设音阶 | 事件提示音频率（Hz，`80 ~ 2500`） |

### `Event` 对象

| 字段 | 类型 | 必填 | 约束 / 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `id` | `string` | 否 | 导入自动生成 | 事件唯一 ID |
| `trackId` | `string` | 是 | 需匹配 `tracks[].id` | 所属分轨 ID |
| `track` | `string` | 否 | 导出自动填充 | 所属分轨名（便于下游直接消费，无需联表） |
| `start` | `number` | 是 | `>= 0` | 事件起始时间（秒） |
| `end` | `number` | 是 | `> start`（最小间隔 `0.02`） | 事件结束时间（秒） |
| `duration` | `number` | 否 | `end - start` | 持续时长（秒，导出时自动写入） |
| `label` | `string` | 是 | — | 离散事件标签名 |
| `confidence` | `number` | 否 | `0.0 ~ 1.0`，默认 `1.0` | 置信度或力度 |
| `note` | `string` | 否 | `""` | 备注/扩展信息 |

### 兼容导入：极简 JSON 数组格式（适合模型预测结果直接拖入预览）

除了完整的 `fl-label-v1` 对象外，工具还兼容直接导入**事件数组** `[...]` 或 `{"events": [...]}`，并自动识别常见字段别名、自动创建分轨：

- 分轨字段别名：`track` / `instrument` / `channel`
- 起始时间别名：`start` / `onset` / `time`
- 结束/时长字段：`end` 或 `duration`（若两者皆缺省，默认给 `0.25s` 方便可视化预览）
- 标签字段别名：`label` / `name` / `tag`

```json
[
  { "track": "Kick",  "start": 0.00, "end": 0.20, "label": "kick",  "confidence": 0.98 },
  { "track": "Snare", "start": 0.50, "duration": 0.22, "label": "snare" }
]
```

---

## 2. CSV 表格格式 (`.csv`)

- **标准表头**：`track,start,end,duration,label,confidence,note`
- 遵循 RFC 4180 转义（含逗号、引号或换行自动用双引号包裹）。
- 导入时若提供表头则按列名自动匹配（支持缺省 `confidence`、`note`，且 `end` 与 `duration` 二选一即可）；若无表头，支持 4 列 (`track,start,end,label`) 或 3 列 (`start,end,label`)。

```csv
track,start,end,duration,label,confidence,note
Kick,0.0000,0.2000,0.2000,kick_downbeat,1.000,
Snare,0.5000,0.7200,0.2200,snare,0.950,accent
```

---

## 3. Audacity / MIR TSV 格式 (`.txt` / `.tsv`)

- **分隔符**：制表符 `\t`（无表头，以 `#` 开头的行将被忽略）
- **导出格式**：`start\tend\ttrack:label`
- **导入兼容**：
  - 3 列：`start\tend\ttrack:label`（若标签中不含 `:`，自动归入 `Imported` 轨）
  - 2 列点事件：`start\tlabel`（自动赋予 `0.2s` 可视块宽）

```tsv
0.0000	0.2000	Kick:kick_downbeat
0.5000	0.7200	Snare:snare
```

---

## 4. Python 校验示例

```python
import json
from jsonschema import validate

with open("fl-label-v1.schema.json", encoding="utf-8") as f:
    schema = json.load(f)

with open("demo_labels.json", encoding="utf-8") as f:
    data = json.load(f)

validate(instance=data, schema=schema)
print("校验通过！事件数:", len(data["events"]))
```
