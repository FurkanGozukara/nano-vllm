<!-- SECOURSES:START -->
<div align="center">

# nano-vLLM: A Small Readable vLLM for Fast Offline Inference

**A lightweight vLLM written from scratch in about 1,200 lines of Python, with prefix caching, tensor parallelism and CUDA graphs. The ACE-Step 1.5 music app installs it.**

<a href="https://www.patreon.com/posts/157675060"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ACE-Step 1.5 XL Premium: Music &amp; Song Generator With 1-Click Install"></a>
<a href="https://furkangozukara.com/apps/ace-step-1-5-xl-premium-music-song-generator-with-1-click-install/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=9C_6qNKjgpA"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ACE-Step 1.5 XL Premium: Music & Song Generator With 1-Click Install](https://www.patreon.com/posts/157675060)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [GeeeekExplorer/nano-vllm](https://github.com/GeeeekExplorer/nano-vllm)

nano-vLLM is a compact version of the vLLM inference engine by GeeeekExplorer. The code stays short and readable and still reaches inference speeds comparable to vLLM.

The SECourses ACE-Step 1.5 XL Premium music generator carries nano-vLLM as a bundled part and installs it with the app. The SECourses commits in this fork only adjust `pyproject.toml`: one metadata line, and Triton is no longer a fixed dependency.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=9C_6qNKjgpA"><img src="https://img.youtube.com/vi/9C_6qNKjgpA/maxresdefault.jpg" width="100%" alt="The All-In-One Local AI Audio App: Music, Stems, SAM Audio, Auto-Trim (ACE-Step XL 1.5)"></a><br><a href="https://www.youtube.com/watch?v=9C_6qNKjgpA"><b>The All-In-One Local AI Audio App: Music, Stems, SAM Audio, Auto-Trim (ACE-Step XL 1.5)</b></a><br><a href="https://furkangozukara.com/videos/this-new-all-in-one-ai-audio-app-changes-everything/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=hzKSt5WUAm0"><img src="https://img.youtube.com/vi/hzKSt5WUAm0/maxresdefault.jpg" width="100%" alt="AI Song Remix on Your Own PC With Zero Watermarks: ACE-Step 1.5 XL Full Remix Guide"></a><br><a href="https://www.youtube.com/watch?v=hzKSt5WUAm0"><b>AI Song Remix on Your Own PC With Zero Watermarks: ACE-Step 1.5 XL Full Remix Guide</b></a><br><a href="https://furkangozukara.com/videos/the-ultimate-local-ai-update-just-dropped-ace-step-1-5-paints-undo/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=2PVmRObV6xI"><img src="https://img.youtube.com/vi/2PVmRObV6xI/maxresdefault.jpg" width="100%" alt="A Real Local Suno Rival? I Tested ACE-Step 1.5 XL Music Generation on My PC"></a><br><a href="https://www.youtube.com/watch?v=2PVmRObV6xI"><b>A Real Local Suno Rival? I Tested ACE-Step 1.5 XL Music Generation on My PC</b></a><br><a href="https://furkangozukara.com/videos/free-suno-killer-i-tested-ace-step-1-5-xl-on-my-pc/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ACE-Step 1.5 XL Premium: Music & Song Generator With 1-Click Install](https://furkangozukara.com/apps/ace-step-1-5-xl-premium-music-song-generator-with-1-click-install/): ACE-Step 1.5 XL Premium generates full songs locally with the Turbo, SFT and Base models; the V8 INT8 update makes SFT and Base songs up to 1.9x faster.
- [Local AI Music Generator: Full Songs With ACE-Step 1.5 XL](https://furkangozukara.com/guides/ai-music-generator-local/): Run ACE-Step 1.5 XL as a local AI music generator: install by GPU size, make and edit a 3-minute song, and see our RTX 5090 and capped 4 to 16 GB tests.
- [AI Music & Song Generation Tutorials: ACE-Step, LeVo and More](https://furkangozukara.com/playlists/music-and-song-generation-ai-models/): Make full songs with vocals and lyrics using local AI music generators on your own PC.
- [Voice, Text-to-Speech, Transcription and Music AI](https://furkangozukara.com/topics/voice-tts-music/): Ultimate TTS and voice cloning, IndexTTS, RVC, Whisper-WebUI transcription, ACE-Step and LeVo song generators, MMAudio and other audio apps.

## 🧩 Related SECourses apps and posts

- **[ACE-Step 1.5 XL Tutorial: Local Music Studio, SAM Audio & Auto-Editor](https://www.patreon.com/posts/161481353)**: ACE-Step XL 1.5 Premium full tutorial: generate, remix and repaint songs locally, split stems with SAM Audio and install on Windows or cloud GPUs. ([guide](https://furkangozukara.com/apps/ace-step-1-5-xl-tutorial-local-music-studio-sam-audio-auto-editor/))
- **[LeVo Song Generator: 1-Click Local Music App With Batch Features](https://www.patreon.com/posts/135592123)**: SECourses LeVo Song Generator makes full songs locally at almost Suno AI Music level; with Int8 a 180-second song needs as low as 12 GB VRAM. ([guide](https://furkangozukara.com/apps/levo-song-generator-1-click-local-music-app-with-batch-features/))

## ❓ Questions and answers

**Which SECourses app installs nano-vLLM?**

[ACE-Step 1.5 XL Premium](https://www.patreon.com/posts/157675060), a local music and song generator. The 1-click installer sets nano-vLLM up for you.

**What is the difference between nano-vLLM and vLLM?**

nano-vLLM is a small rewrite for offline inference and for learning how such an engine works. vLLM is the full project with serving features and many more models.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

<p align="center">
<img width="300" src="assets/logo.png">
</p>

<p align="center">
<a href="https://trendshift.io/repositories/15323" target="_blank"><img src="https://trendshift.io/api/badge/repositories/15323" alt="GeeeekExplorer%2Fnano-vllm | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
</p>

# Nano-vLLM

A lightweight vLLM implementation built from scratch.

## Key Features

* 🚀 **Fast offline inference** - Comparable inference speeds to vLLM
* 📖 **Readable codebase** - Clean implementation in ~ 1,200 lines of Python code
* ⚡ **Optimization Suite** - Prefix caching, Tensor Parallelism, Torch compilation, CUDA graph, etc.

## Installation

```bash
pip install git+https://github.com/GeeeekExplorer/nano-vllm.git
```

## Model Download

To download the model weights manually, use the following command:
```bash
huggingface-cli download --resume-download Qwen/Qwen3-0.6B \
  --local-dir ~/huggingface/Qwen3-0.6B/ \
  --local-dir-use-symlinks False
```

## Quick Start

See `example.py` for usage. The API mirrors vLLM's interface with minor differences in the `LLM.generate` method:
```python
from nanovllm import LLM, SamplingParams
llm = LLM("/YOUR/MODEL/PATH", enforce_eager=True, tensor_parallel_size=1)
sampling_params = SamplingParams(temperature=0.6, max_tokens=256)
prompts = ["Hello, Nano-vLLM."]
outputs = llm.generate(prompts, sampling_params)
outputs[0]["text"]
```

## Benchmark

See `bench.py` for benchmark.

**Test Configuration:**
- Hardware: RTX 4070 Laptop (8GB)
- Model: Qwen3-0.6B
- Total Requests: 256 sequences
- Input Length: Randomly sampled between 100–1024 tokens
- Output Length: Randomly sampled between 100–1024 tokens

**Performance Results:**
| Inference Engine | Output Tokens | Time (s) | Throughput (tokens/s) |
|----------------|-------------|----------|-----------------------|
| vLLM           | 133,966     | 98.37    | 1361.84               |
| Nano-vLLM      | 133,966     | 93.41    | 1434.13               |


## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=GeeeekExplorer/nano-vllm&type=Date)](https://www.star-history.com/#GeeeekExplorer/nano-vllm&Date)
