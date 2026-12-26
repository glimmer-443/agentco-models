# agentco-models

Model files used by AgentCo's optional voice features. Each model is a release of this repository, with its own licence and origin. / AgentCo 可选语音功能使用的模型文件。每个模型是一个单独的 Release，各有自己的许可证和来源。

## voice-model-20260804 — streaming Paraformer zh-en (int8)

| | |
|---|---|
| Use / 用途 | Speech to text, Chinese and English / 中英文语音转写 |
| Origin / 来源 | [funasr/paraformer-zh-streaming](https://huggingface.co/funasr/paraformer-zh-streaming/tree/apache-2.0-20260804), tag `apache-2.0-20260804` |
| Licence / 许可证 | Apache License 2.0, copyright the FunASR authors ([text](LICENSE-paraformer.txt)) |
| Changes / 改动 | Exported to ONNX, quantized to int8, metadata for sherpa-onnx added; not trained further / 导出为 ONNX、量化为 int8、加入 sherpa-onnx 所需元数据；没有再训练 |
| Training data / 训练数据 | About 60,000 hours of annotated Mandarin speech; the publisher does not state its source / 约 6 万小时标注普通话语音，发布方未说明来源 |
| SHA-256 | `fd0818615bdbb9d93f03b75229172cbf12df93440619d9575f0f9ac2c4da9f7a` |

This is not an official FunASR release. / 本仓库不是 FunASR 官方发布。
