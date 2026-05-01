# 🏁 STOP SIGNAL TASK · 停止信号任务

> 一个用于实验心理学课堂演示的经典抑制控制实验，单文件部署，开箱即用。

---

## 📖 关于本实验

**停止信号任务（Stop Signal Task, SST）** 由 Logan 与 Cowan 于 1984 年提出，是研究**反应抑制**（response inhibition）的经典实验范式。实验要求被试对频繁出现的 Go 刺激（箭头方向）做出快速按键反应，但在少数试次中（~25%），刺激出现后会延迟一定时间呈现停止信号——此时被试必须**抑制住即将执行的反应**。

SST 的核心理论框架是 Logan & Cowan (1984) 的 **"赛马模型"（Horse-Race Model）**：Go 过程与 Stop 过程是两个独立竞争的过程，哪个先达到阈限就决定了行为结果。通过系统操纵停止信号延迟（Stop Signal Delay, SSD），可以估算出**停止信号反应时（Stop Signal Reaction Time, SSRT）**——一个无法直接观测的、衡量抑制控制效率的隐性指标。

该范式广泛用于 ADHD、物质成瘾、强迫症、冲动控制障碍等临床研究，以及执行功能的认知神经科学基础研究（前额叶-基底节环路）。

本程序以 **"赛道信号灯 · Race Track Signal"** 设计语言构建——暗色仪表板背景、绿色箭头 Go / 红色光晕 Stop、Orbitron 仪表字体、即时视觉与音效反馈——营造"速度与克制之间的紧张感"，适合课堂演示、认知实验方法教学与基础科研数据采集。

---

## 🎮 实验设计

### 流程

```
欢迎页（输入被试信息：学号 / 姓名 / 被试编号）
    ↓
说明页（三卡片：Go 反应 → Stop 抑制 → 速度优先）
    ↓
练习阶段（32 Go + 4 Stop，含逐次反馈）
    ↓
Block 1 → Block 2 → Block 3 → Block 4
  （每 Block: 50 Go + 17 Stop = 67 试次）
    ↓
结果页（SSRT / Go RT / Go 正确率 / Stop 成功率 + CSV 导出）
```

### 试次类型

| 类型 | 占比 | 刺激 | 要求 |
|:----:|:----:|:-----|:-----|
| **Go** | 75% (200) | ← 或 →（绿色箭头） | 尽快按对应方向键 |
| **Stop** | 25% (68) | 箭头先绿后红 + 红色光环 + 蜂鸣 | **抑制反应，不按键** |

### 实验参数

| 参数 | 取值 | 说明 |
|:-----|:-----|:-----|
| Go 试次 | 200（4 Block × 50） | 箭头方向随机（左/右各 50%） |
| Stop 试次 | 68（4 Block × 17） | 伪随机穿插，不连续出现 |
| 练习试次 | 36（32 Go + 4 Stop） | 含逐次视觉 + 音效反馈 |
| 总试次 | 268（含练习） | 实验部分约 18–22 分钟 |
| 注视点 | 500 ms | 白色十字 |
| Go 反应窗口 | 1000 ms | 超时记为遗漏（miss） |
| 试次间隔 (ITI) | 500 ms | 含反馈显示 |
| 按键映射 | ← 左方向键 / → 右方向键 | 也支持点击屏幕按钮 |

### SSD 跟踪（自适应阶梯法）

| 参数 | 取值 |
|:-----|:-----|
| 初始 SSD | 250 ms |
| 步长 | 50 ms |
| 下限 | 50 ms |
| 上限 | 800 ms |
| 跟踪逻辑 | 停止成功 → SSD + 50 ms（更难）<br/>停止失败 → SSD − 50 ms（更容易） |
| 阶梯数量 | 4 个独立 staircase（每实验 Block 一个） |

> 独立 staircase 设计使 SSD 始终收敛到被试的 ~50% 停止成功率附近，确保 SSRT 估计的统计效率。

### 核心因变量（DV）

| 指标 | 公式 | 解读 |
|:-----|:-----|:-----|
| **SSRT**（停止信号反应时） | mean Go RT − median SSD | 抑制过程的潜伏期，越小 → 抑制越快 |
| **Go 正确率** | Go 正确次数 / Go 总次数 | 数据质量指标（应 > 90%） |
| **Go 遗漏率** | Go 未反应次数 / Go 总次数 | 注意/动机检查 |
| **Go 错误率** | Go 方向错误次数 / Go 总次数 | 规则理解检查 |
| **Stop 成功率** | Stop 成功抑制次数 / Stop 总次数 | 应接近 50%（staircase 收敛时） |
| **SSD 轨迹** | 各 Block 的 SSD 变化序列 | 反映适应过程 |

---

## ✨ 功能特性

- **零依赖**：单个 `index.html` 文件，无外部资源、无网络请求（Google Fonts CDN 可选），双击即可运行
- **被试多身份录入**：欢迎页支持学号、姓名、被试编号三项，至少填写一项即可进入
- **4-Block 独立 staircase**：每个实验 Block 拥有独立的 SSD 阶梯，跟踪更稳健
- **自适应 SSD**：Stop 成功 → SSD 延长 50ms（更难），Stop 失败 → SSD 缩短 50ms（更容易），自动收敛到 50% 成功率
- **即时视觉反馈**：
  - 正确 → 绿色闪光 + 上行二音
  - 错误 → 红色闪光 + 飘字 "✕" + 下行低吼
  - Stop 成功 → 飘字 "STOPPED" + 低沉确认音
  - Stop 失败 → 红色闪光 + 飘字 "FAILED" + 警报音
  - 遗漏 → 飘字 "TOO SLOW"
- **停止信号三通道**：箭头变红 + 红色光环脉冲 + 尖锐蜂鸣音，确保被试不会错过
- **🔊 音效合成**：使用 Web Audio API 实时合成全部音效（注视点 tick、正确/错误/停止信号/阶段完成），按 `M` 键静音
- **实时 HUD**：顶部仪表板显示被试编号、试次进度、Block、Go 正确率、Stop 成功率
- **Block 间休息**：每阶段结束显示"PIT STOP"休息页，被试自主控制继续时间
- **赛道信号灯视觉风格**：暗色仪表板（#0D1114）+ 绿色 Go（#00E676）+ 红色 Stop（#FF2E2E）+ Orbitron / Rajdhani 字体，营造速度与克制的紧张感
- **CSV 导出**：一键导出完整数据（UTF-8 含 BOM），含主试次表、SSRT / Go RT / 汇总统计、元数据、原子事件
- **Hub 上传**：内置 `uploadToHub()`，配置 `COLLECTOR_URL` 后自动将数据上传至 Psychology Data Hub
- **响应式布局**：960px / 640px 双断点，手机上按钮足够大、HUD 精简

---

## 📊 数据格式

点击结果页的 **"Export Data · 导出 CSV"** 按钮，将下载一个 UTF-8（含 BOM）的 CSV 文件，文件名格式：

```
SST_<participant_id>_<YYYYMMDD>_<HHMMSS>.csv
```

CSV 包含 **4 个区段**：

### 1️⃣ 主试次表

| 字段 | 说明 |
|:-----|:-----|
| `participant_id` | 被试编号 |
| `trial` | 全局试次序号（1-based） |
| `block` | 所属阶段（`practice` / 1 / 2 / 3 / 4） |
| `trial_type` | 试次类型（`go` / `stop`） |
| `direction` | 箭头方向（`left` / `right`） |
| `result` | 结果（`go_correct` / `go_wrong` / `go_miss` / `stop_success` / `stop_failed`） |
| `rt_ms` | 反应时（ms，从刺激出现到按键；未反应时为空） |
| `responded` | 是否按键（1 / 0） |
| `stop_signal_delay_ms` | 实际 SSD（Stop 试次；Go 试次为空） |
| `ssd_current_ms` | 当前 Block 的 SSD 设定值（供分析参考） |
| `stimulus_onset_iso` | 刺激出现的 ISO 时间戳 |
| `rt_ms_since_start` | 距实验开始的毫秒数 |

### 2️⃣ 汇总统计

`ssrt_ms`、`mean_go_rt_ms`、`median_ssd_ms`、`go_accuracy_pct`、`stop_success_pct`、Go 正确/遗漏/错误次数、Stop 成功/失败次数。

### 3️⃣ 元数据

被试 ID 及标签、实验起止 ISO 时间戳。

### 4️⃣ 原子事件

每次按键（`response`）与停止信号（`stop_signal`）的时间戳（距实验开始的 ms）。

---

## 📁 文件结构

```
.
├── README.md
└── index.html    # 全部代码：HTML + CSS + JavaScript，约 1,288 行，含详细中文注释
```

---

## 🚀 快速开始

### 方式 1：本地直接打开

下载 `index.html`，双击即可在浏览器中运行。

### 方式 2：本地服务器（推荐，支持 Hub 上传）

```bash
python3 -m http.server 8000
# 或
npx serve
```

然后访问 `http://localhost:8000`。

### 方式 3：免费在线部署

直接上传到 [Vercel](https://vercel.com) / [Netlify](https://netlify.com) / GitHub Pages 即可。

---

## 🛠️ 自定义与二次开发

所有可调参数集中在 `<script>` 顶部的 `CONFIG` 对象中。用任意文本编辑器打开 `index.html`：

### 修改试次数量

```javascript
const CONFIG = {
  TOTAL_GO_TRIALS:     200,   // Go 试次总数
  TOTAL_STOP_TRIALS:    68,   // Stop 试次总数（≈25%）
  BLOCKS:                4,   // 实验阶段数
  PRACTICE_TRIALS:      32,   // 练习试次（全 Go，末尾自动加 4 Stop）
  // ...
};
```

### 修改 SSD 跟踪行为

```javascript
SSD_START_MS:         250,   // 初始 SSD
SSD_STEP_MS:           50,   // 升降步长
SSD_MIN_MS:            50,   // 下限（防止 SSD 太低 Stop 不可能成功）
SSD_MAX_MS:           800,   // 上限（防止 SSD 太高 Stop 不可能失败）
```

> ⚠️ 上下限设定需保持在合理范围：下限过低则 Stop 几乎不可能成功，上限过高则被试总能成功抑制。经典范围：50–1000 ms。

### 修改时间窗口

```javascript
FIXATION_DURATION_MS: 500,   // 注视点时长
GO_RESPONSE_WINDOW_MS:1000,  // Go 反应窗口（超时 = 遗漏）
ITI_MS:               500,   // 试次间隔
```

### 修改停止信号类型

停止信号当前为 **视觉 + 听觉双重信号**（红色光晕 + 蜂鸣）。若只需单一通道，在 `triggerStopSignal()` 函数中注释掉对应行即可。若想只用听觉（纯音），建议增加 SSD 以弥补纯听觉信号的"警觉优势"。

### 修改按键映射

当前为 ← 和 → 方向键 + 屏幕按钮。若需改为其他按键（如 `F` / `J`），在 `handleResponse()` 函数中将 `'ArrowLeft'` / `'ArrowRight'` 替换为目标键值，并同步修改 HUD 按钮文字。

### 修改主题颜色

定位到 `<style>` 块开头的 `:root` CSS 变量：

```css
:root {
  --bg:        #0D1114;   /* 整体背景 */
  --bg-deep:   #080B0D;   /* 舞台径向渐变中心 */
  --paper:     #161B1F;   /* HUD / 卡片背景 */
  --go-green:  #00E676;   /* Go 箭头颜色 */
  --stop-red:  #FF2E2E;   /* Stop 信号颜色 */
  --stop-glow: rgba(255,46,46,0.45);  /* Stop 光晕 */
  --amber:     #FFB300;   /* 警告色（遗漏、错误） */
  --blue:      #448AFF;   /* HUD 强调色 */
  --font-display: 'Orbitron', 'Rajdhani', sans-serif;
  --font-body:    'Rajdhani', 'Noto Sans SC', system-ui, sans-serif;
}
```

---

## 🖥️ 浏览器兼容性

支持所有现代浏览器（Chrome / Firefox / Safari / Edge 最近 2 年版本）。不支持 IE。

推荐分辨率：≥ 1280×720。在 960px 与 640px 处自动切换响应式布局，移动端可使用屏幕按钮操作。

---

## 📚 参考文献

Logan, G. D., & Cowan, W. B. (1984). On the ability to inhibit thought and action: A theory of an act of control. *Psychological Review, 91*(3), 295–327. <https://doi.org/10.1037/0033-295X.91.3.295>

Logan, G. D. (1994). On the ability to inhibit thought and action: A users' guide to the stop signal paradigm. In D. Dagenbach & T. H. Carr (Eds.), *Inhibitory processes in attention, memory, and language* (pp. 189–239). Academic Press.

Verbruggen, F., Aron, A. R., Band, G. P. H., Beste, C., Bissett, P. G., Brockett, A. T., … Boehler, C. N. (2019). A consensus guide to capturing the ability to inhibit actions and impulsive behaviors in the stop-signal task. *eLife, 8*, e46323. <https://doi.org/10.7554/eLife.46323>

Band, G. P. H., van der Molen, M. W., & Logan, G. D. (2003). Horse-race model simulations of the stop-signal procedure. *Acta Psychologica, 112*(2), 105–142. <https://doi.org/10.1016/S0001-6918(02)00079-3>

---

## 🤝 Skill与其他实验项目

本项目的设计与文档结构运用到 [psychology-experiment-builder](https://github.com/conglinxiumu-ops/psychology-experiment-builder) Skill 。其他心理学实验项目陆续更新中，可在 [conglinxiumu-ops](https://github.com/conglinxiumu-ops/) Github仓库中查询下载。

---

## 📄 许可证

本项目采用 **MIT License** 开源，您可以自由地使用、修改和分发，无论是用于教学演示还是学术研究。

---

<div align="center">

**🏁 STOP SIGNAL TASK**

*Made for the curious minds of Experimental Psychology.*

</div>
