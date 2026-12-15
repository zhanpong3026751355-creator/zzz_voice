# zzz_voice

三位角色（爱芮 / 南宫 / 千夏）的中文语音语料库，按角色分目录、按句切分，附带逐句文本索引清单，可直接用于语音合成、音色转换、语音识别等模型的训练与评测。

## 项目介绍

本仓库收录三个角色的对白音频，每条音频对应一句独立台词，文件名由内部音频 ID 命名，文本、角色、语种通过同目录的 `.list` 索引文件关联。

| 角色 | 目录 | 音频数量 | 音频体积 |
| --- | --- | --- | --- |
| 爱芮（Airi） | `Airi/72107/` | 76 | 36.32 MB |
| 南宫（Nangong） | `Nangong/72107/` | 97 | 50.68 MB |
| 千夏（Sunna） | `Sunna/72107/` | 108 | 53.00 MB |
| 合计 | — | 281 | 约 140 MB |

音频规格：

- 容器：WAV（RIFF/PCM）
- 采样率：48000 Hz
- 声道：单声道
- 位深：16 bit
- 码率：96 KB/s

## 目录结构

```text
zzz_voice/
├── Airi/
│   ├── 72107/                    # 爱芮音频，共 76 条
│   └── 爱芮_72107.list           # 爱芮文本索引
├── Nangong/
│   ├── 72107/                    # 南宫音频，共 97 条
│   └── 南宫_72107.list           # 南宫文本索引
├── Sunna/
│   ├── 72107/                    # 千夏音频，共 108 条
│   └── 千夏_72107.list           # 千夏文本索引
├── .gitignore
└── README.md
```

## 索引清单格式

`.list` 为 UTF-8 文本，一行一条，字段以 `|` 分隔：

```text
文件名|角色名|语种|文本内容
1006456212.wav|爱芮|ZH|啊，千夏的心愿特别真诚，特别勇敢，我也完全被打动了。
```

- 文件名：相对同目录 `72107/` 的音频文件名
- 角色名：中文角色名（爱芮 / 南宫 / 千夏）
- 语种：`ZH`，中文
- 文本内容：该条音频对应的台词文本

清单行数与音频文件数一一对应（76 / 97 / 108），无缺失、无冗余条目。

## 安装步骤

仓库只包含音频与文本，无第三方代码依赖。获取数据：

```bash
git clone https://github.com/zhanpong3026751355-creator/zzz_voice.git
cd zzz_voice
```

如需运行下方的示例脚本，安装 Python 3.9+ 与音频处理依赖：

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install soundfile numpy
```

注意：仓库体积约 140 MB，首次克隆耗时取决于网络。浅克隆可只取最新提交：

```bash
git clone --depth 1 https://github.com/zhanpong3026751355-creator/zzz_voice.git
```

## 使用方法

### 1. 按索引遍历数据集

```python
import os

ROOT = os.path.dirname(os.path.abspath(__file__))

CHARACTERS = {
    "Airi": ("Airi", "爱芮_72107.list"),
    "Nangong": ("Nangong", "南宫_72107.list"),
    "Sunna": ("Sunna", "千夏_72107.list"),
}


def load_manifest(char_dir: str, list_name: str):
    """解析 .list 清单，返回 (音频绝对路径, 角色, 语种, 文本) 的生成器。"""
    list_path = os.path.join(ROOT, char_dir, list_name)
    audio_dir = os.path.join(ROOT, char_dir, "72107")
    with open(list_path, encoding="utf-8") as f:
        for line_no, line in enumerate(f, 1):
            line = line.strip()
            if not line:
                continue
            parts = line.split("|", 3)
            if len(parts) != 4:
                raise ValueError(f"{list_path}:{line_no} 字段数不为 4: {line!r}")
            filename, role, lang, text = parts
            wav_path = os.path.join(audio_dir, filename)
            if not os.path.exists(wav_path):
                raise FileNotFoundError(wav_path)
            yield wav_path, role, lang, text


if __name__ == "__main__":
    total = 0
    for key, (char_dir, list_name) in CHARACTERS.items():
        count = 0
        for wav_path, role, lang, text in load_manifest(char_dir, list_name):
            count += 1
            # 训练流程在此处读取音频，例如：
            # import soundfile as sf
            # audio, sr = sf.read(wav_path, dtype="float32")
        total += count
        print(f"{key}: {count} 条")
    print(f"合计: {total} 条")
```

### 2. 单条音频读取

```python
import soundfile as sf

audio, sample_rate = sf.read("Airi/72107/1006456212.wav", dtype="float32")
print(audio.shape, sample_rate)   # (采样点数,) 48000
```

### 3. 接入语音训练框架

数据已按「角色目录 + 逐句音频 + `文件名|角色|语种|文本` 清单」组织，可直接转换为常见训练格式：

- 语音合成 / 声音克隆：将 `.list` 转成框架要求的 `wav|speaker|lang|text` 单文件清单，或按角色拆分为多个说话人清单
- 音色转换（RVC 等）：将某角色 `72107/` 下的 WAV 直接作为训练集音频目录
- 语音识别：使用 `文本内容` 字段作为标注，单声道 48 kHz 音频可按需重采样到 16 kHz

### 4. 数据完整性自检

```python
import os

for char_dir, list_name in [("Airi", "爱芮_72107.list"),
                            ("Nangong", "南宫_72107.list"),
                            ("Sunna", "千夏_72107.list")]:
    with open(os.path.join(char_dir, list_name), encoding="utf-8") as f:
        listed = {line.split("|", 1)[0] for line in f if line.strip()}
    on_disk = {n for n in os.listdir(os.path.join(char_dir, "72107")) if n.endswith(".wav")}
    print(char_dir, "清单", len(listed), "文件", len(on_disk), "缺失", len(listed - on_disk), "多余", len(on_disk - listed))
```

正常输出每行 `缺失 0 多余 0`。

## 版本记录

- `v1.0.0` — 首次发布：三位角色共 281 条中文语音及对应文本索引。

## 版权与使用范围

音频素材版权归原权利方所有，本仓库仅作技术研究与学习交流之用，请勿用于商业用途或二次分发。
