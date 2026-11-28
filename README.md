# llsp3 ⇄ Python

Bidirectional converter between LEGO SPIKE App projects (`.llsp3`) and SPIKE 3 MicroPython.
Single-file, front-end only, zero dependencies, works offline.
The UI is bilingual — click **中文 / EN** in the top-right corner.

**[→ Open the converter](https://duckducktw.github.io/llsp3-python/)** · [中文說明](#中文說明)

![Blocks → Python](docs/blocks-to-python.png)

![Python → Blocks, English UI](docs/python-to-blocks-en.png)

## Usage

1. Open the page (or download `index.html` and double-click it)
2. Drop a `.llsp3` (blocks project / Python project) or a plain `.py` — the direction is detected automatically
3. Download the `.llsp3` and drag it into the SPIKE App; it opens in the matching editor

## Directions

| Input | Output |
|---|---|
| `type: word-blocks` (blocks project) | SPIKE 3 MicroPython source + a Python-mode `.llsp3` (`.py` download also available) |
| `type: python` (Python project) or `.py` | Word Blocks + a blocks-mode `.llsp3` |
| EV3 Lab `.ev3` (one or many `.ev3p` programs) | SPIKE 3 MicroPython + a blocks-mode `.llsp3` |
| SPIKE blocks / Python | EV3 Lab `.ev3` (one `.ev3p` per custom block) |

![Python → Blocks](docs/python-to-blocks.png)

## EV3 (`.ev3`) support

EV3 Lab projects are a zip of `.ev3p` programs written as LabVIEW *dataflow* XML, so the converter
has to bridge four structural differences:

| | EV3 Lab | SPIKE |
|---|---|---|
| Ports | outputs `A`–`D`, inputs `1`–`4` | one shared `A`–`F` |
| Values | pulled in over **wires** (`Result → A/B/X/Y`) | reporter blocks **nested** inside inputs |
| Execution | sequence wire, fan-out runs all branches | top-to-bottom stack |
| Units | ultrasonic in cm / inches | `distance_sensor.distance()` is **mm** (×10 / ×25.4 on conversion) |

![EV3 → Blocks](docs/ev3-to-blocks.png)

Port mapping is automatic and collision-free: motors keep their EV3 letters (`A`–`D`), sensors take
the remaining letters in order (input 1 → `C`, 2 → `D`, …). The mapping is printed in the
conversion notes — wire the robot accordingly.
EV3 timers have no SPIKE API, so the converter tracks an estimated `_timer` from accumulated sleeps.
Programs become `async def` custom blocks; the project's first program becomes `main()`.
Anything still unmapped (e.g. array variables) is listed in the notes.

**Writing EV3** is the mirror image: each `async def` becomes its own `.ev3p` (custom block), the
`runloop.run(...)` entry point becomes the main program, nested reporter blocks are pulled back out
into separate comparison blocks joined by data wires, and the project skeleton (`Project.lvprojx`,
`Activity.x3a`, …) is cloned from a stock EV3 Lab project so the file opens normally.
Not yet translated back: `if/else` (split into sequential statements, with a warning), `wait` in ms,
arrays, and custom-block parameters.

## `.llsp3` format

An `.llsp3` file is just a zip:

| manifest `type` | Contents |
|---|---|
| `word-blocks` | `manifest.json` + `scratch.sb3` (a nested zip holding a Scratch 3 `project.json`) + `icon.svg` |
| `python` | `manifest.json` + `projectbody.json` (`{"main": "<full source>"}`) + `icon.svg` |

## Mapping (blocks → Python)

| Word Blocks | Python (SPIKE 3 API) |
|---|---|
| Motor X turn for N degrees | `await motor.run_for_degrees(port.X, N, velocity)` |
| Motor X go to position P | `await motor.run_to_relative_position(port.X, P, velocity, direction=...)` |
| Motor X start at power N % | `motor.set_duty_cycle(port.X, N)` |
| Set motor speed to N % | `_speeds[port.X] = N * 10` (no such API in Word Blocks — tracked by the converter) |
| Reset degrees counted | `motor.reset_relative_position(port.X, 0)` |
| Set movement motors | `motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)` |
| Start moving at left/right speed N / M | `motor_pair.move_tank(motor_pair.PAIR_1, N*10, M*10)` |
| Reflected light / color is black | `color_sensor.reflection(port.C)` / `color_sensor.color(port.C) == color.BLACK` |
| Wait N seconds / wait until | `await runloop.sleep_ms(N*1000)` / `while not cond: await runloop.sleep_ms(10)` |
| Custom block | `async def name(...)`, called with `await name(...)` |

Power % maps to open-loop duty cycle; speed % maps to closed-loop deg/s (% × 10) — the same
semantics as Word Blocks.

## Accuracy

- **Round trip**: blocks → Python → blocks → Python is **line-for-line identical**
  (tested on the `Convert From EV3-2` project: 278 blocks, 11 custom blocks).
- Generated `.llsp3`: valid zip CRC, manifest key set identical to official products,
  Python-mode source passes `ast.parse`.
- Unsupported blocks/statements leave a `# ⚠ unsupported` comment in place and are listed in
  the on-page reminder list — nothing is dropped silently.

### Why converted loops get an extra `await runloop.sleep_ms(10)`

Word Blocks loops yield to the VM on every iteration; Python does not. Awaiting a coroutine that
never awaits anything inside (a custom block that only writes motor power, for example) does **not**
hand control back — the hub is hogged, the program cannot be stopped and it looks frozen. The
converter therefore appends `await runloop.sleep_ms(10)` to any loop whose body cannot yield, and
clamps motor power to ±100 (`_duty()`) the same way Word Blocks does.

Verified with a fake SPIKE API harness (`asyncio` + simulated motors/sensors): the fixed output
completes in 3.48 s of simulated time with power inside range, while the old output never terminates.

## Known limitations

- "Move for X cm" needs wheel-circumference conversion; the default assumes a 56 mm wheel — adjust it yourself.
- Reverse conversion only understands calls to the official SPIKE 3 API. Third-party modules / `import`s do not become blocks.
- Reverse turns `while not …` into "repeat until" (the block version yields every iteration, so the original sleep is redundant).
- Sound `.wav` and image `.svg` assets are not carried over.

## Development

Everything between `/*==CORE-START==*/` and `/*==CORE-END==*/` in `index.html` is the pure
conversion core (no DOM access). Extract it and run it in Node:

```js
const core = html.split('/*==CORE-START==*/')[1].split('/*==CORE-END==*/')[0];
const M = new Function(core + '; return {generate, readLlsp3, buildPythonLlsp3, buildBlocksLlsp3, Rev};')();
```

## License

MIT

---

# 中文說明

LEGO SPIKE App 的 `.llsp3` 專案 ⇄ SPIKE 3 MicroPython **雙向轉換器**。
單一 HTML 檔、純前端、零依賴、可離線用。介面中英雙語——右上角 **中文 / EN** 切換。

**[→ 線上使用](https://duckducktw.github.io/llsp3-python/)**

## 用法

1. 開網頁（或把 `index.html` 下載後雙擊）
2. 拖入 `.llsp3`（積木專案／Python 專案）或 `.py`，**自動判斷方向**
3. 下載 `.llsp3` → 拖進 SPIKE App，會用對應的編輯器打開

## 轉換方向

| 輸入 | 輸出 |
|---|---|
| `type: word-blocks`（積木專案） | SPIKE 3 MicroPython 原始碼 ＋ Python 模式 `.llsp3`（可另存 `.py`） |
| `type: python`（Python 專案）或 `.py` | Word Blocks 積木 ＋ 積木模式 `.llsp3` |
| EV3 Lab `.ev3`（可含多個 `.ev3p` 程式） | SPIKE 3 MicroPython ＋ 積木模式 `.llsp3` |
| SPIKE 積木／Python | EV3 Lab `.ev3`（每個自訂積木一個 `.ev3p`） |

## EV3（`.ev3`）支援

EV3 Lab 的專案是一包 `.ev3p`（LabVIEW 資料流 XML），所以轉換要跨過四個結構差異：

| | EV3 Lab | SPIKE |
|---|---|---|
| 埠 | 輸出 `A`~`D`、輸入 `1`~`4` | 共用一組 `A`~`F` |
| 取值 | 用**資料線**拉（`Result → A/B/X/Y`） | 回報積木**直接塞進**輸入 |
| 執行順序 | 序列線，分岔就全部執行 | 由上而下的堆疊 |
| 單位 | 超音波用 cm／inch | `distance_sensor.distance()` 是 **mm**（轉換時 ×10／×25.4） |

埠映射會自動避碰：馬達沿用 EV3 字母（`A`~`D`），感測器依序拿剩下的字母（輸入 1 → `C`、2 → `D`…），
映射結果會列在「轉換提醒」裡，請照那個接線。
EV3 計時器沒有對應 API，轉換器會用累計睡眠估算一個 `_timer`。
每個 `.ev3p` 會變成一個 `async def` 自訂積木，專案的第一個程式當 `main()`；還沒對應的積木（例如陣列變數）會列在提醒裡。

**反向寫出 EV3** 是鏡像動作：每個 `async def` 變成一個獨立 `.ev3p`（自訂積木），`runloop.run(...)` 的進入點當主程式，
巢狀回報積木會被拆成獨立的比較積木＋資料線；專案骨架（`Project.lvprojx`、`Activity.x3a`…）沿用原廠空白專案，所以 EV3 Lab 開得起來。
還沒轉回去的：`if/else`（攤平成順序並警告）、毫秒等待、陣列、自訂積木參數。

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

### 為什麼轉出來的迴圈會多一行 `await runloop.sleep_ms(10)`

積木的迴圈每圈都會讓出給 VM，Python 不會。`await` 一個內部完全沒有 await 的自訂積木
（例如只寫馬達功率的積木）**不會**把控制權交回去 —— Hub 被吃住、程式停不下來，看起來就是卡死。
所以轉換器會在「本體沒有任何會讓出動作」的迴圈尾端補 `await runloop.sleep_ms(10)`，
馬達功率也照積木的規則裁到 ±100（`_duty()`）。

用假的 SPIKE API（`asyncio` ＋ 模擬馬達／感測器）實測：修好的輸出在模擬時間 3.48 秒跑完、
功率都在範圍內；修之前的輸出則是永遠跑不完。

## 已知限制

- 「移動幾公分」需要輪徑換算，預設 56 mm 輪，請自行調整。
- 反向只認得 SPIKE 3 官方 API 的呼叫；第三方函式庫、`import` 其他模組不會變積木。
- 反向的 `while not …` 會變成「重複直到」（積木版每圈自動讓出，原本的 sleep 多餘）。
- 音效 `.wav`、圖像 `.svg` 資產不會搬過去。

## 開發

`index.html` 內 `/*==CORE-START==*/ … /*==CORE-END==*/` 是純轉換核心（不碰 DOM），
可以直接抽出來在 Node 跑：

```js
const core = html.split('/*==CORE-START==*/')[1].split('/*==CORE-END==*/')[0];
const M = new Function(core + '; return {generate, readLlsp3, buildPythonLlsp3, buildBlocksLlsp3, Rev};')();
```

## 授權

MIT
