---
library_name: transformers
license: other
license_name: qwen-community-1.0
license_link: LICENSE
pipeline_tag: image-text-to-text
base_model: Qwen/Qwen3.8-Flash-Next
language:
  - en
  - zh
tags:
  - nex-n3
  - semiconductor
  - ic-design
  - eda
---

<p align="center">
  <img src="https://huggingface.co/nex-agi/Nex-N2.6/resolve/main/assets/nex-logo.svg" alt="Nex-AGI" width="160" />
</p>

<h1 align="center">Nex-N3-IC-Flash</h1>

<p align="center">
  💻 <a href="https://github.com/sii-nex/Nex-N3-IC-Flash">GitHub</a>&nbsp; · &nbsp;
  🤗 <a href="https://huggingface.co/nex-agi/Nex-N3-IC-Flash">Hugging Face</a>&nbsp; · &nbsp;
  🤖 <a href="https://modelscope.cn/models/nex-agi/Nex-N3-IC-Flash">ModelScope</a>&nbsp; · &nbsp;
  🌐 <a href="https://nex-agi.com/">Website</a>
</p>

Nex-N3-IC-Flash is a multimodal agentic model from Nex-AGI, built on [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) for the semiconductor industry. Engineered to drive circuit simulators and EDA tools in long-horizon workflows, it supports analog circuit design, digital design and verification, physical design, computational lithography (OPC), and chip testing.

## Highlights

- 🔌 **Analog circuit design:** Nex-N3-IC-Flash scored 81.3 on Analog Design Bench and 35.2 on AnalogPortBench, up from 36.0 and 18.5 for the base model, Qwen3.8-Flash-Next.
- 🧩 **Digital design and verification:** Nex-N3-IC-Flash scored 90.2 on HWE-Bench v1.1 and 85.4 on CVDP Verified, up from 89.5 and 82.8 for the base model.
- 🗺️ **Physical design:** Nex-N3-IC-Flash scored 92.8 on PostEDA-Bench, the highest among all compared models, and 93.8 on PDAgent-Bench QA, up from 71.0 and 89.5 for the base model.

## Performance

| Domain | Benchmark | [Nex-N3-IC](https://huggingface.co/nex-agi/Nex-N3-IC) | [Nex-N3-IC-Flash](https://huggingface.co/nex-agi/Nex-N3-IC-Flash) | Qwen3.8-Flash-Next | GLM-5.3 | DeepSeek-V4.1-Flash-1017 | Kimi-K3.1-Pro | GPT-6.1 Sol | Claude Opus 5.5 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Analog IC | Analog Design Bench<sup><a href="#benchmark-note-1">1</a></sup> | 90.0 | 81.3 | 36.0 | 32.7 | 77.3 | 88.0 | 90.0 | 97.3 |
| Analog IC | AnalogPortBench<sup><a href="#benchmark-note-2">2</a></sup> | 53.7 | 35.2 | 18.5 | 18.5 | 25.9 | 50.0 | 53.7 | 53.7 |
| Digital IC | CVDP Verified<sup><a href="#benchmark-note-3">3</a></sup> | 88.1 | 85.4 | 82.8 | 83.3 | 86.9 | 87.4 | 89.3 | — |
| Digital IC | HWE-Bench v1.1<sup><a href="#benchmark-note-4">4</a></sup> | 93.5 | 90.2 | 89.5 | 90.4 | 92.6 | 92.6 | 97.1 | 99.0 |
| Physical design | PostEDA-Bench<sup><a href="#benchmark-note-5">5</a></sup> | 92.7 | 92.8 | 71.0 | — (text-only) | 86.8 | 91.7 | 89.7 | — |
| Physical design | PDAgent-Bench QA<sup><a href="#benchmark-note-6">6</a></sup> | 96.7 | 93.8 | 89.5 | — (text-only) | 93.7 | 95.9 | 96.8 | — |

<p id="benchmark-note-1"><sup>1</sup> <b>Analog Design Bench:</b> Codex harness, 4-hour limit per attempt, 32K output tokens per request, 200K context. Temperature 1.0, top_p 0.95, reasoning effort <code>max</code> (<code>xhigh</code> for Qwen-based models).</p>
<p id="benchmark-note-2"><sup>2</sup> <b>AnalogPortBench:</b> Pass rate over all 54 problems, simulated with ngspice-47 and the SKY130 PDK. GPT-6.1 Sol and Claude Opus 5.5 scores are from the upstream paper at medium reasoning effort. Other models use their highest reasoning effort with 96K output tokens.</p>
<p id="benchmark-note-3"><sup>3</sup> <b>CVDP Verified:</b> From the <a href="https://chipagents.ai/research/open-rtl-benchmarks">ChipAgents open RTL benchmarks</a>, evaluated with the Codex harness.</p>
<p id="benchmark-note-4"><sup>4</sup> <b>HWE-Bench v1.1:</b> Codex harness, 2-hour limit per task, 256K context, 128K output tokens.</p>
<p id="benchmark-note-5"><sup>5</sup> <b>PostEDA-Bench:</b> Up to 200 turns, 96K output tokens, 256K context.</p>
<p id="benchmark-note-6"><sup>6</sup> <b>PDAgent-Bench QA:</b> Curated 133-question open subset with disambiguated prompts and corrected reference rubrics. All models are judged by gpt-6.1-sol.</p>

## Usage

### Deployment

Single node with 8 GPUs:

```bash
python -m sglang.launch_server \
  --model-path /path/to/Nex-N3-IC-Flash \
  --served-model-name Nex-N3-IC-Flash \
  --host 0.0.0.0 \
  --port 8000 \
  --tp-size 8 \
  --attn-dp-size 8 \
  --context-length 262144 \
  --dtype bfloat16 \
  --mem-fraction-static 0.80 \
  --chunked-prefill-size 8192 \
  --cuda-graph-backend-prefill disabled \
  --reasoning-parser qwen3 \
  --tool-call-parser qwen3_coder
```

### Recommended settings

- `temperature`: 1.0
- `top_p`: 0.95
- `top_k`: 40
- Maximum context length: 256K tokens (262,144)

### Reasoning effort

Nex-N3-IC-Flash uses thinking mode by default. `reasoning_effort` accepts `low`, `medium` or `xhigh`. The default is `xhigh`, which our evaluations also use.

## License & Citation

Nex-N3-IC-Flash is released under the [Qwen Community License 1.0](LICENSE).

```bibtex
@misc{nex_n3_ic_flash,
  title        = {Nex-N3-IC-Flash},
  author       = {{Nex-AGI}},
  year         = {2026},
  howpublished = {\url{https://github.com/sii-nex/Nex-N3-IC-Flash}}
}
```
