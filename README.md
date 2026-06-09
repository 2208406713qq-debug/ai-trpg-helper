# AI TRPG Helper

本项目先从本地语音流水线开始：录音、切段、说话人识别、转写、跑团日志。第一版把模型接口做成可替换，便于在本地模型效果不够时再切到 API。

详细构筑方案见 [docs/voice-pipeline.md](docs/voice-pipeline.md)。

## 当前原型

- 参与者注册：主持人 / 玩家 / 角色名。
- 声纹识别接口：支持预录音提取 embedding，当前测试使用 deterministic fixture embedding。
- ASR 接口：支持本地模型 adapter，当前测试使用测试音频对应的字幕 fixture。
- 流水线：音频片段 -> 说话人 -> 文本 -> 跑团日志。
- 自测：覆盖项目根目录测试音频和已知说话人文本。

## 运行测试

```powershell
& 'C:\Users\Administrator\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe' run_tests.py
```

如果你已经安装了自己的 Python：

```powershell
python run_tests.py
```

## 运行 fixture CLI

```powershell
& 'C:\Users\Administrator\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe' trpg_voice.py --fixture
```

## 下一步接真实模型

第一优先级建议：

1. VAD：`silero-vad` 或轻量能量 VAD。
2. ASR：`FunASR` / `SenseVoice`，中文优先。
3. 声纹：`SpeechBrain ECAPA-TDNN`。
4. 音频捕获：麦克风用 `sounddevice`，Windows 系统声音用 `PyAudioWPatch` 或 WASAPI loopback。

真实模型 adapter 已预留在 `src/ai_trpg_helper/voice/adapters/`。
