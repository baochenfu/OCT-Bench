
<div align="center">

# Can Multimodal Large Language Models Understand OCT?

</div>

## Table of Contents
- 🔔 [News](#news)
- 🌟 [Overview](#overview)
- 🤗 [Dataset](#dataset)
- 🛠️ [Requirements and Installation](#requirements-and-installation)
- 💥 [Inference](#inference)
- 🤖 [Evaluation](#evaluation)
  
## 🔔 News <a id="news"></a>


- **[2026.07.17]** Code is available now!

## 🌟 Overview <a id="overview"></a>

<p align="center">
  <img src="fig/overview.png" alt="Overview" width="550">
</p>

We construct **MMKU-Bench**, a comprehensive benchmark for multimodal knowledge updating, using free-form natural language knowledge to evaluate the effectiveness, robustness, and logical consistency of various knowledge injection methods.

![Pipeline](fig/pipline.png)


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


```
## 💥 Inference <a id="inference"></a>

```
python inference.py \
  --input data/input.jsonl \
  --output data/output.jsonl \
  --model_path /path/to/InternVL2.5-sft
```
## 🤖 Evaluation <a id="evaluation"></a>

```
python evaluation/eval_acc_f1.py \
  --test_file data/vqa_test.jsonl \
  --inference_file results/inference.jsonl \
  --output_file results/eval_results.jsonl
```




