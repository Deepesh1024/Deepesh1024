<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0d1117,55:4c1d95,100:7c3aed&text=Deepesh%20Kumar%20Jha&fontColor=ffffff&fontSize=44&fontAlignY=36&desc=VLM%20Research%20Scientist%20Intern%20%C2%B7%20Sandlogic&descSize=16&descAlignY=58" alt="Deepesh Kumar Jha" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=640&lines=Building+a+reasoning+MoE+VLM+from+scratch;A+decision+model+for+manufacturing+agents;RL+that+makes+small+models+beat+bigger+ones" alt="Building a reasoning MoE VLM from scratch, a decision model for manufacturing agents, and RL that makes small models beat bigger ones"/>
</p>

<p align="center">
  <a href="https://deepesh-kumar-jha-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/deepesh-jha"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/citations?hl=en&user=7WlduAYAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="mailto:d4deepeshpro@gmail.com"><img src="https://img.shields.io/badge/Email-7C3AED?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

I'm a VLM Research Scientist Intern at [Sandlogic](https://www.sandlogic.com), where I lead two programs: a reasoning Mixture-of-Experts vision-language model we are building from scratch, and a decision model for agentic manufacturing automation. On the side I train small vision-language models with reinforcement learning until they beat bigger ones, and I check every claim with a paired significance test. I'm finishing a B.Tech in Computer Science at Alliance University (2027).

## What I'm building

### 1. A reasoning MoE VLM, from scratch

<img src="assets/moe-roadmap.svg" alt="Roadmap: 7 phases, phases 1 to 3 complete, producing an expert-merging method, a routing algorithm and an expert-specialisation measure" width="100%"/>

The model has 40B parameters with 3B active per token. I defined the architecture and a 7-phase roadmap organised by capability, with one goal: fewer experts should need to fire for each output. Three phases are done, and each gave us something new: a method for merging experts, a routing algorithm, and a way to measure how specialised an expert really is. Reasoning and coding come in through capability and router distillation from Qwen-235B and DeepSeek-V3, using LoRA or full fine-tuning depending on what each capability costs.

Two public pieces sit next to this work. [capability](https://github.com/Deepesh1024/capability) tests whether a per-expert capability signal predicts the damage from removing that expert; across five MoE models (OLMoE, Qwen1.5-MoE, DeepSeek-V2-Lite, gpt-oss-20b, Qwen3-30B-A3B) it does in all 15 bf16 layers tested (Holm p = 0.0025). The expert-merging paper is under double-blind review, so its code stays private until the decision.

### 2. A decision model for manufacturing agents

I lead a program to build the model that makes decisions inside agentic manufacturing automation. I delivered a working first version early, and it is now in use and being tested in product workflows with large global automotive manufacturers. I now lead research on the transformer architecture at its core, so that decisions are more accurate and cheap enough in compute to run on every step of a workflow. The details are confidential.

### 3. RL that makes small models beat bigger ones

[DimBench-RL](https://github.com/Deepesh1024/DimBench-RL) is a procedural generator of engineering drawings with exactly known answers, a rule-based verifier on the parsed answer, and GRPO and DPO training of Qwen3-VL on top.

<img src="assets/small-beats-big.svg" alt="Bar chart: Qwen3-VL-2B untrained 47.8%, 4B untrained 70.0%, 8B untrained 71.4%, 4B with GRPO 81.6%" width="100%"/>

After GRPO, the 4B model scores 81.6% on 500 held-out drawings against 71.4% for the untrained 8B, using half the token budget. On the unseen drawing style the 8B still wins (59.0% vs 51.6%), and the repo says so.

<img src="assets/grpo-vs-dpo.svg" alt="Bar chart on the unseen style: base 256 tokens 32.8%, base 1024 tokens 51.0%, DPO 58.4%, GRPO 66.2%" width="100%"/>

On the 2B model, GRPO adds 15 points on a drawing style it never trained on, compared with the untrained model given four times the tokens, and it beats DPO. DPO learns from pairs sampled from the base model, so it can't teach a skill the base model never shows. The repo also documents a reward shortcut the policy found and a bug in my own benchmark that I fixed and re-ran everything after. Serving runs on vLLM: batching gives 21× throughput, with 47 ms to first token.

<p align="center">
  <img src="https://raw.githubusercontent.com/Deepesh1024/DimBench-RL/main/docs/samples_v2.png" alt="Sample DimBench-RL drawings: training style on top, unseen style below" width="88%"/>
  <br/><sub>DimBench-RL drawings: the training style (top) and the unseen style used for testing (bottom)</sub>
</p>

Next is multi-turn GRPO for a browser agent in sandboxed environments.

## Other projects

| Project | What it is | Result |
|---|---|---|
| [NVMirror](https://github.com/Deepesh1024/NVMirror) | A complete LLVM backend for a SIMT GPU: instruction selection, linear-scan register allocation, a latency-hiding scheduler | The cycle model estimates 47.6% fewer cycles on a 128×128 matmul |
| [ROCmForge](https://github.com/Deepesh1024/ROCmForge-Porter) | CUDA-to-ROCm porting: an LLM classifies each kernel, then deterministic templates write the HIP or Triton code | The model never writes code, so ports are reproducible |
| [Feynman-SYMKAN](https://github.com/Deepesh1024/Feyman-SYMKAN) | Physics-informed graph networks that turn a Feynman diagram into its symbolic squared amplitude | Diagrams are read as graphs, not token sequences |
| [Ontogenetic Intelligence System](https://github.com/Deepesh1024/Ontogenetics-infant) | A computational model of infant development: learning to perceive, move and explore from nothing | Research prototype |
| [MambaVision raster attention](https://github.com/Deepesh1024/mambavision-raster-attn) | Tested whether strip-shaped attention windows suit document images better than square ones | They don't, and the repo explains why |
| [Multi-tenant GPU scheduling](https://github.com/Deepesh1024/multitenant) | Quantum-inspired scheduling of real PyTorch workloads across shared GPUs | Groundwork for my thesis on Multi-Instance GPU co-scheduling |
| [Quantization × temperature study](https://github.com/AdityaX18/multi_model_quant_study) (co-built) | 7 GGUF quantization levels against fp16 on small tool-calling models, crossed with sampling temperature | About 300,000 generations with paired seeds |
| [AdamOps](https://pypi.org/project/adamops/) | An end-to-end MLOps library on PyPI | I led the 4-person team that built it |

## Before Sandlogic

At ARC-Net (ARTPARK, IISc) I built a multimodal assessment system from scratch with one data scientist, combining Whisper, PaddleOCR and body-movement analysis, then scaled it to production and led the 5-engineer team that delivered it. It agreed with expert evaluators 98.54% of the time and served 2,000+ daily users at IISc and IIM Bangalore at 99.9% uptime. Before that I interned at ARTPARK.

I also co-founded Cognitive MetricLabs, an explainable-AI lab, where I built NSGA, an explainable decision engine that pairs transformer embeddings with a hard-constraint rule graph and a weighted Hungarian solver and gives a human-readable reason for every decision (validated by IISc faculty and labs), and DOT, a skill-verification product used by 3 startups.

## Papers and awards

- Co-author, Springer ICICC 2025 ([DOI 10.1007/978-981-96-6906-6_11](https://doi.org/10.1007/978-981-96-6906-6_11))
- MoE expert merging, under double-blind review at ICLR
- Gold, Google Developer Groups Battle of Bytes 2026
- Top 10 national finalist, IIT Kharagpur Kshitij 2025 (data science)

## Tools

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,cpp,linux,docker,kubernetes,aws,git&perline=8" alt="Python, PyTorch, C++, Linux, Docker, Kubernetes, AWS, Git"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Hugging%20Face-TRL%20%C2%B7%20PEFT-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face TRL and PEFT"/>
  <img src="https://img.shields.io/badge/vLLM-serving-30A2FF?style=flat-square" alt="vLLM"/>
  <img src="https://img.shields.io/badge/DeepSpeed%20%C2%B7%20FSDP-training-0A0A0A?style=flat-square" alt="DeepSpeed and FSDP"/>
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
  <img src="https://img.shields.io/badge/ROCm%20%C2%B7%20HIP-ED1C24?style=flat-square&logo=amd&logoColor=white" alt="ROCm and HIP"/>
  <img src="https://img.shields.io/badge/Triton-kernels-6B21A8?style=flat-square" alt="Triton"/>
  <img src="https://img.shields.io/badge/LLVM-262D3A?style=flat-square&logo=llvm&logoColor=white" alt="LLVM"/>
</p>

## Get in touch

I'm glad to talk about MoE routing and expert specialisation, RL with verifiable rewards for VLMs, or decision models that have to explain themselves. Email d4deepeshpro@gmail.com or message me on [LinkedIn](https://www.linkedin.com/in/deepesh-jha).

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:7c3aed,45:4c1d95,100:0d1117" alt="" width="100%"/>
