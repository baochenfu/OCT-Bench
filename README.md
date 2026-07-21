
<div align="center">

# Can Multimodal Large Language Models Understand OCT?

[![arXiv](https://img.shields.io/badge/arXiv-2607.16609-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.16609)
[![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-OCT-f59e0b)](https://huggingface.co/datasets/baochenfu/OCT-Bench)
[![GitHub](https://img.shields.io/badge/github-OCT-blue?logo=github&logoColor=white)](https://github.com/baochenfu/OCT-Bench)

</div>

## Table of Contents
- 🔔 [News](#news)
- 🌟 [Overview](#overview)
- 🤗 [Dataset](#dataset)
- 🛠️ [Requirements and Installation](#requirements-and-installation)
- 💥 [Inference](#inference)
- 🤖 [Evaluation](#evaluation)
  
## 🔔 News <a id="news"></a>

- **[2026.07.21]** Our paper is publicly available at 📄[arXiv](https://arxiv.org/abs/2607.16609)
- **[2026.07.18]** We release the OCT-Bench dataset at 🤗 [Huggingface Dataset](https://huggingface.co/datasets/baochenfu/OCT-Bench).
- **[2026.07.17]** Code is available now!

## 🌟 Overview <a id="overview"></a>

<p align="center">
  <img src="fig/overview.png" alt="Overview">
</p>

We construct **OCT-Bench**, a comprehensive benchmark for evaluating multimodal large models on optical coherence tomography (OCT) understanding. The benchmark covers diverse tasks spanning low-level perception, fine-grained anatomical recognition, clinical interpretation, and medical reasoning, aiming to systematically assess the visual comprehension, domain knowledge, and reasoning capabilities of existing multimodal models in ophthalmic imaging.

![Pipeline](fig/pipline.png)

## 🤗 Dataset <a id="dataset"></a>

You can download 🤗**OCT-Bench**  from the Hugging Face:
[OCT-Bench](https://huggingface.co/datasets/baochenfu/OCT-Bench).

The expected structure of files is:

```
OCT-Bench
├── images
│   ├── OCT5K
│   ├── OCTDL
│   └── ...
└── VQA
    ├── T01_VQA.jsonl
    ├── T02_VQA.jsonl
    └── ...
    
```
## 🛠️ Requirements and Installation<a id="requirements-and-installation"></a>

```
Please refer to the code repository:

https://github.com/vllm-project/vllm

https://github.com/ZJU4HealthCare/HealthGPT

https://github.com/alibaba-damo-academy/Lingshu_MCP

https://github.com/ZJUI-AI4H/Hulu-Med

https://github.com/mbzuai-oryx/MediX-R1

https://github.com/UbiquantAI/Fleming-VL
```
## 💥 Inference <a id="inference"></a>

```
conda activate vllm

bash run_vllm.sh
```
## 🤖 Evaluation <a id="evaluation"></a>

The evaluation results are automatically saved to:

```text
./results/<model_name>/summary.json
```

