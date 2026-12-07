# Deepesh Kumar Jha

I work on two problems: making large models cheaper to run without losing what they know, and training vision-language models with reinforcement learning against rewards that can be checked exactly. Most of my work ends in a number with a paired test behind it, and I publish the runs that failed alongside the ones that worked.

Right now I'm a VLM Research Scientist Intern at [Sandlogic](https://www.sandlogic.com), where I lead post-training of a 40B-parameter Mixture-of-Experts vision-language model (3B active). I'm finishing a B.Tech in Computer Science at Alliance University (2027).

[Portfolio](https://my-portfolio-five-mu-15.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/deepesh-jha) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=7WlduAYAAAAJ) · d4deepeshpro@gmail.com

## What I'm working on

- **Compressing MoE models.** At Sandlogic I distill capabilities and routing from Qwen-235B and DeepSeek-V3 into our 40B MoE, and I built an expert-merging method that cuts OLMoE from 64 to 48 experts at 19.88 WikiText-2 perplexity, where the merging baselines I re-implemented (MC-SMoE, HC-SMoE, Sub-MoE) land between 26.74 and 34.84. That paper is under double-blind review, so the code stays private until the decision.
- **Measuring what experts actually do.** [capability](https://github.com/Deepesh1024/capability) tests whether a per-expert capability signal predicts the damage from removing that expert. Across five MoE models (OLMoE, Qwen1.5-MoE, DeepSeek-V2-Lite, gpt-oss-20b, Qwen3-30B-A3B) it does in all 15 bf16 layers tested (Holm p = 0.0025) and in none of the quantized ones. Paper in preparation.
- **RL for vision-language models.** Extending DimBench-RL from single answers to multi-step agent tasks.

## Selected projects

| Project | What it is | Result |
|---|---|---|
| [DimBench-RL](https://github.com/Deepesh1024/DimBench-RL) | GRPO and DPO post-training of Qwen3-VL on engineering drawings, with a procedural generator, an exact rule-based verifier and vLLM serving | The trained 4B scores 81.6% against 71.4% for the untrained 8B on 500 held-out drawings (McNemar p = 1e-6) and uses 40% fewer tokens. Serving: 21× throughput from batching, 47 ms to first token. The README also documents a reward shortcut the model found and a benchmark bug I fixed and re-ran. |
| Mixed-precision MoE experts | Keeps the experts a domain needs in 16-bit, moves the rest to 8 or 4-bit | At 64.5% of the original memory, GSM8K perplexity is 6.01 against 5.95 for the full model; pruning to the same memory gives 7.87. |
| [NVMirror](https://github.com/Deepesh1024/NVMirror) | A complete LLVM backend for a SIMT GPU: instruction selection, linear-scan register allocation, a latency-hiding scheduler | The cycle model estimates 47.6% fewer cycles on a 128×128 matmul. |
| [ROCmForge](https://github.com/Deepesh1024/ROCmForge-Porter) | CUDA-to-ROCm porting: an LLM classifies each kernel, then deterministic templates write the HIP or Triton code | Keeps the model out of the code-writing step, so ports are reproducible. |
| [Quantization × temperature study](https://github.com/AdityaX18/multi_model_quant_study) (co-built) | 7 GGUF quantization levels against fp16 on small tool-calling models, crossed with sampling temperature | About 300,000 generations with paired seeds and a measured noise floor. |
| [MambaVision raster attention](https://github.com/Deepesh1024/mambavision-raster-attn) | Tested whether strip-shaped attention windows suit document images better than square ones | They don't. The repo explains why, which I found as useful as a win would have been. |
| [Feynman-SYMKAN](https://github.com/Deepesh1024/Feyman-SYMKAN) | Physics-informed graph neural networks that turn a Feynman diagram into its symbolic squared amplitude | Treats diagrams as graphs instead of token sequences. |
| [Ontogenetic Intelligence System](https://github.com/Deepesh1024/Ontogenetics-infant) | A computational model of infant development: learning to perceive, move and explore from scratch | Research prototype. |
| [Multi-tenant GPU scheduling](https://github.com/Deepesh1024/multitenant) | Quantum-inspired scheduling of real PyTorch workloads across shared GPUs | Groundwork for my thesis on co-scheduling mixed-precision jobs on Multi-Instance GPUs. |
| [AdamOps](https://pypi.org/project/adamops/) | An end-to-end MLOps library on PyPI | I led the 4-person team that built it. |

## Before this

At ARC-Net (IISc) I went from lead researcher to project lead, running a 5-engineer team that shipped a multimodal assessment system combining Whisper, PaddleOCR and body-movement analysis. It agreed with expert evaluators 98.54% of the time and served 2,000+ daily users at IISc and IIM Bangalore on AWS at 99.9% uptime. I also co-founded Cognitive MetricLabs, an explainable-AI lab, and interned at ARTPARK.

## Papers and recognition

- Co-author, Springer ICICC 2025 ([DOI 10.1007/978-981-96-6906-6_11](https://doi.org/10.1007/978-981-96-6906-6_11))
- MoE expert merging, under double-blind review at ICLR
- Gold, Google Developer Groups Battle of Bytes 2026
- Top 10 national finalist, IIT Kharagpur Kshitij 2025 (data science)

## Tools I use most

PyTorch, Hugging Face (Transformers, TRL, PEFT), vLLM, DeepSpeed and FSDP for training and serving. CUDA, ROCm/HIP, Triton and LLVM when the work goes below the framework. Docker, Kubernetes and AWS to ship it.

## Get in touch

I'm happy to talk about MoE compression, RL with verifiable rewards, or evaluation that holds up to a paired test. Email d4deepeshpro@gmail.com or message me on [LinkedIn](https://www.linkedin.com/in/deepesh-jha).
