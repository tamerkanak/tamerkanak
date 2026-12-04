### Hi, I'm Tamer 👋

AI Engineer building **real-time Turkish voice agents**: the speech recognition, speech synthesis and turn-taking models behind them, and the inference stack that makes them fast enough for a live phone call.

- 🎙️ AI Engineer at **MANK Yazılım**, shipping self-hosted voice agents on LiveKit (on-prem or on our own GPUs)
- 🔬 I own the speech-model track: research, benchmark and develop STT, TTS, VAD and turn-taking models, then turn the numbers into model decisions
- 🎓 M.Sc. in Computer Engineering at Dokuz Eylül University · B.Sc. from Aydın Adnan Menderes University (high honors)

#### What I work on

- **Speech-to-text**: Turkish ASR fine-tuning and evaluation (Whisper large-v3 / turbo, Qwen3-ASR), streaming transcription
- **Text-to-speech**: Turkish voices end to end (data, training, voice cloning, streaming synthesis) with VoxCPM2, Orpheus, F5-TTS, StyleTTS2
- **VAD & turn-taking**: knowing when to listen and when to speak (Silero VAD, Smart Turn, VAP-style models, barge-in)
- **Inference**: vLLM / SGLang serving, FP8 and 4-bit quantization, fused kernels, TTFB / RTF / concurrency profiling
- **Evaluation**: reproducible benchmarks with WER/CER under explicit Turkish text normalization, UTMOS, speaker similarity and human-calibrated naturalness scoring

#### Selected projects

| Project | What it does |
|---|---|
| [turkish-finetuned-faster-whisper](https://github.com/tamerkanak/turkish-finetuned-faster-whisper) | LoRA fine-tuning of Whisper on Turkish speech, exported to CTranslate2 for faster-whisper |
| [company-documents-rag](https://github.com/tamerkanak/company-documents-rag) | Conversational Q&A over internal company documents with retrieval-augmented generation |
| [AI129](https://github.com/tamerkanak/AI129) | AI Klinik: a clinical-reasoning trainer for medical students |
| [literature-review-app](https://github.com/tamerkanak/literature-review-app) | Builds a literature review automatically from academic papers |
| [classification-metrics-explainer](https://github.com/tamerkanak/classification-metrics-explainer) | Interactive Turkish guide to classification metrics |

Before MANK, at Sirius AI Tech I led the company's first Turkish TTS voice models from data to production and cut LLM inference latency by about 90%.

#### Toolbox

`Python` `PyTorch` `Hugging Face` `PEFT / LoRA` `vLLM` `SGLang` `CTranslate2` `LiveKit` `WebRTC` `WebSockets` `Docker` `GCP` `Linux` `Slurm`

#### Elsewhere

[tamerkanak.tech](https://tamerkanak.tech) · [LinkedIn](https://www.linkedin.com/in/tamerkanak/) · [Hugging Face](https://huggingface.co/tamerkanak) · [Kaggle](https://www.kaggle.com/tamerkanak) · tamerkanak75@gmail.com
