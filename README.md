# Aly 画布本地模型下载

点击模型名称查看下载文件和使用说明。文件按模型独立维护，已安装相同版本的用户可复用原文件。

| 模型与下载 | 用途 | 下载内容 | 文件校验 |
| --- | --- | --- | --- |
| [FLUX.2 Klein 4B](https://github.com/HunterAyi/Aly-Canvas-Models/releases/tag/klein-4b-4.0.0-r1) | 本地打光 | 10 个分卷，沿用画布 v0.8.8 附件 | [SHA-256](manifests/klein-4b-4.0.0-r1.json) |
| [IndexTTS 2.0](https://github.com/HunterAyi/Aly-Canvas-Models/releases/tag/indextts-2.0.0-r1) | 本地配音 | 6 个分卷，沿用画布 v0.8.8 附件 | [SHA-256](manifests/indextts-2.0.0-r1.json) |
| [Whisper Small](https://github.com/HunterAyi/Aly-Canvas-Models/releases/tag/whisper-small-openfilm-0.5.5-r1) | 剪辑字幕转写 | 单个 ZIP | [SHA-256](manifests/whisper-small-openfilm-0.5.5-r1.json) |
| [Whisper Large v3 Turbo](https://github.com/HunterAyi/Aly-Canvas-Models/releases/tag/whisper-large-v3-turbo-openfilm-0.5.5-r1) | 剪辑字幕转写 | 单个 ZIP | [SHA-256](manifests/whisper-large-v3-turbo-openfilm-0.5.5-r1.json) |
| [Seed-VC V1](https://github.com/HunterAyi/Aly-Canvas-Models/releases/tag/seed-vc-v1-r1) | 对白与歌声换声 | 部分托管，3 个 ZIP，详见下方说明 | [SHA-256](manifests/seed-vc-v1-r1.json) |

## 下载前请确认

Klein 和 IndexTTS 需要下载同一组的全部分卷，放在同一目录后用支持分卷的工具打开 .001。使用 IndexTTS 前请阅读并遵守 [bilibili 模型使用许可协议](https://github.com/index-tts/index-tts/blob/main/LICENSE_ZH.txt)。

Whisper 两个版本可按需选择。解压后保留 models 目录结构，在支持本地适配的画布版本中选择解压目录。

Seed-VC 目前只托管部分文件。原始源码包由上游提供。歌声分离依赖的 HDemucs 权重仅供科研使用，本仓库未分发该权重。当前画布需要整套文件才能通过安装检查。详见 [上游说明](https://github.com/facebookresearch/demucs/issues/327)。

模型依赖对应的运行环境。请保留包内版权声明，遵守各模型和配套组件许可。

[画布主程序](https://github.com/HunterAyi/Aly-Canvas) · [模型总清单](models.json)
