# 首次使用示例录音（Windows CPU 模式快速验证）

本目录提供一段 22 秒的自制中文语音样例（`sample_demo.mp3`，约 135 KB）和预期输出（`sample_demo.expected.md`），用于在安装完成后快速验证端到端转写链路。

## 1. 先跑环境自检

```powershell
.\.venv\Scripts\feed2llm doctor
```

确认核心依赖均为 `[OK]`；如果你用 `-Cpu` 安装且机器带 NVIDIA 显卡，自检会明确提示缺少 CUDA 12 运行库并自动使用 CPU 模式（无需额外折腾）。

## 2. 跑通第一次转换（约 145 MB `base` 模型，CPU 模式实测转写约 2–3 秒）

```powershell
.\.venv\Scripts\feed2llm examples\sample_demo.mp3 --model base --device cpu --lang zh --no-copy -o .\data\demo_out
```

输出文件会生成在 `.\data\demo_out\` 下，结构应与 [`sample_demo.expected.md`](sample_demo.expected.md) 一致。

> 说明：`--model base`（约 145 MB）适合首次快速验通，中文个别同音词（如「示例」「链接」）可能存在轻微误差；正式转写建议使用默认的 `large-v3-turbo`（约 1.6 GB）或 `small`（约 465 MB）。
