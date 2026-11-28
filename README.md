# llsp3 ⇄ Python

LEGO SPIKE App 的 `.llsp3` 專案 ⇄ SPIKE 3 MicroPython **雙向轉換器**。
單一 HTML 檔、純前端、零依賴、可離線用：

**[→ 線上使用](https://duckducktw.github.io/llsp3-python/)**

![積木 → Python](docs/blocks-to-python.png)

## 用法

1. 開網頁（或把 `index.html` 下載後雙擊）
2. 拖入 `.llsp3`（積木專案／Python 專案）或 `.py`，**自動判斷方向**
3. 下載 `.llsp3` → 拖進 SPIKE App，會用對應的編輯器打開

## 轉換方向

| 輸入 | 輸出 |
|---|---|
| `type: word-blocks`（積木專案） | SPIKE 3 MicroPython 原始碼 ＋ Python 模式 `.llsp3`（可另存 `.py`） |
| `type: python`（Python 專案）或 `.py` | Word Blocks 積木 ＋ 積木模式 `.llsp3` |

![Python → 積木](docs/python-to-blocks.png)

## `.llsp3` 格式

`.llsp3` 就是 zip：

| manifest `type` | 內容 |
|---|---|
| `word-blocks` | `manifest.json` ＋ `scratch.sb3`（內含 Scratch 3 `project.json`）＋ `icon.svg` |
| `python` | `manifest.json` ＋ `projectbody.json`（`{"main": "<整份原始碼>"}`）＋ `icon.svg` |

## 轉換對照（積木 → Python）

| Word Blocks | Python（SPIKE 3 API） |
|---|---|
| 馬達 X 依速度轉 N 度 | `await motor.run_for_degrees(port.X, N, velocity)` |
| 馬達 X 轉到位置 P | `await motor.run_to_relative_position(port.X, P, velocity, direction=...)` |
| 馬達 X 以 N % 功率啟動 | `motor.set_duty_cycle(port.X, N)` |
| 設定馬達速度 N % | `_speeds[port.X] = N * 10`（Word Blocks 沒有對應 API，自己記） |
| 重置角度計數 | `motor.reset_relative_position(port.X, 0)` |
| 設定移動馬達 | `motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)` |
| 左右速度 N / M 開始移動 | `motor_pair.move_tank(motor_pair.PAIR_1, N*10, M*10)` |
| 反射光／偵測到黑色 | `color_sensor.reflection(port.C)`／`color_sensor.color(port.C) == color.BLACK` |
| 等待 N 秒／等待直到 | `await runloop.sleep_ms(N*1000)`／`while not 條件: await runloop.sleep_ms(10)` |
| 自訂積木 | `async def 名稱(...)`，呼叫處 `await 名稱(...)` |

功率 % 走開迴路（duty cycle）、速度 % 走閉迴路（deg/s，% × 10）——跟 Word Blocks 的語意一致。

## 準確度

- **往返測試**：積木 → Python → 積木 → Python，輸出**逐行完全相同**（用 `Convert From EV3-2` 專案，278 個積木、11 個自訂積木）。
- 產出的 `.llsp3`：zip CRC 正常、manifest 鍵集與官方產物相同、Python 模式程式碼通過 `ast.parse`。
- 未支援的積木／陳述式會標 `# ⚠ 未支援` 並列在「轉換提醒」，不會被默默吃掉。

## 已知限制

- 「移動幾公分」需要輪徑換算，預設 56 mm 輪，請自行調整。
- 反向只認得 SPIKE 3 官方 API 的呼叫；第三方函式庫、`import` 其他模組不會變積木。
- 反向的 `while not …` 會變成「重複直到」（積木版每圈自動讓出，原本的 sleep 多餘）。
- 開機動畫／音效檔不會搬（`.wav`、`.svg` 資產不處理）。

## 開發

`index.html` 內 `/*==CORE-START==*/ … /*==CORE-END==*/` 是純轉換核心（不碰 DOM），
可以直接抽出來在 Node 跑：

```js
const core = html.split('/*==CORE-START==*/')[1].split('/*==CORE-END==*/')[0];
const M = new Function(core + '; return {generate, readLlsp3, buildPythonLlsp3, buildBlocksLlsp3, Rev};')();
```

## 授權

MIT
