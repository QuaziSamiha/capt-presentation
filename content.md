For your **ViCaPT: Vision-Aware Capsule Prompt-Tuning for Image-to-Text Generation** proposal, the evaluation should focus on three major aspects:

- **Caption quality:** How accurately the model generates English and Bangla captions.
- **Parameter and computational efficiency:** How efficiently the model learns.
- **Attention analysis:** Whether vision-aware capsules effectively interact with visual tokens.

These directly correspond to your research objectives on pages 4, 15 and 20. Your related work, CaPT [1], PAELLA [4] and ViPCap [5], also provides the foundation for selecting these metrics.

I recommend adding the following slide **after page 25 and before References**.

## **1. Slide-ready content**

# **Proposed Evaluation Metrics**

**Caption Quality**

- BLEU-1 to BLEU-4
- METEOR
- ROUGE-L
- CIDEr

  Similarity to reference captions

**Parameter Efficiency**

- Trainable parameters
- Trainable parameter ratio (%)

  Cost of model adaptation

**Computational Efficiency**

- Training time
- GPU memory usage
- Inference latency

  Computational resource requirements

**Attention Analysis**

- Capsule–visual token attention
- Layer-wise attention visualization

  Investigate the attention-anchor hypothesis

Goal: High-quality bilingual captions with minimal trainable parameters.

Evaluation inspired by CaPT [1], DePT [2], PAELLA [4] and ViPCap [5].

## **2. Understand each evaluation metric**

| Metric                   | What it measures                                 | Desired  |
| ------------------------ | ------------------------------------------------ | -------- |
| BLEU-1                   | Individual word matching                         | ↑ Higher |
| BLEU-2                   | Two-word sequence matching                       | ↑ Higher |
| BLEU-3                   | Three-word sequence matching                     | ↑ Higher |
| BLEU-4                   | Four-word sequence matching                      | ↑ Higher |
| METEOR                   | Word alignment, precision and recall             | ↑ Higher |
| ROUGE-L                  | Longest common word subsequence                  | ↑ Higher |
| **CIDEr**                | Agreement with multiple human reference captions | ↑ Higher |
| **Trainable parameters** | Number of parameters updated                     | ↓ Lower  |
| **Training time**        | Time required for model adaptation               | ↓ Lower  |
| GPU memory               | Peak memory consumption                          | ↓ Lower  |
| Inference latency        | Time required to generate a caption              | ↓ Lower  |

CIDEr is particularly relevant because it was specifically designed for image caption evaluation and measures agreement with multiple reference captions.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv+1



## **3. Connection with your relevant work**

| Evaluation metric    | Supporting paper                 |
| -------------------- | -------------------------------- |
| BLEU-4               | ViPCap [5]                       |
| METEOR               | ViPCap [5]                       |
| CIDEr                | DePT [2], PAELLA [4], ViPCap [5] |
| Trainable parameters | CaPT [1], PAELLA [4]             |
| Training time        | CaPT [1], DePT [2]               |
| GPU memory           | DePT [2]                         |
| Attention analysis   | CaPT [1]                         |
| ROUGE-L              | Additional proposed metric       |
| Inference latency    | Additional proposed metric       |

## **4. Proposed baseline comparison**

To evaluate whether your contribution is effective, compare the following methods using the same backbones and dataset splits.

| Method                     | Purpose                                 |
| -------------------------- | --------------------------------------- |
| Full Fine-Tuning           | Performance reference                   |
| Conventional Prompt-Tuning | Standard PEFT baseline                  |
| Deep Prompt-Tuning         | Layer-wise prompting baseline           |
| Projection only            | Without capsule guidance                |
| Task-only capsule          | Without image-aware capsule information |
| **ViCaPT (Ours)**          | Proposed complete framework             |

The last three configurations will help establish whether image-aware capsule construction actually contributes to performance.

## **5. Important consideration for Bangla**

Evaluate English and Bangla captions separately using Flickr30k and BanglaView, respectively.

Use consistent language-appropriate tokenization. METEOR requires a suitable Bangla implementation, while standard SPICE depends on English-oriented linguistic parsing. Therefore, I would not include SPICE as a primary bilingual evaluation metric without further adaptation.

A small human evaluation of **visual correctness, fluency and relevance** would also strengthen your Bangla evaluation.

## **6. What to say in your presentation**

> To evaluate our proposed ViCaPT framework, we plan to consider four major aspects: caption quality, parameter efficiency, computational efficiency and attention analysis.
>
> For caption quality, we will use BLEU, METEOR, ROUGE-L and CIDEr. For efficiency, we will measure trainable parameters, training time and GPU memory usage.
>
> Furthermore, inspired by the original CaPT paper, we will analyze capsule–visual token attention to investigate whether our proposed capsules can act as visual attention anchors.
>
> Our objective is to achieve competitive caption quality with fewer trainable parameters.

**My recommendation:** Your three most important evaluation measurements are **CIDEr, trainable parameter percentage and training time**. Attention analysis should additionally be included to investigate your proposed capsule mechanism. These are planned evaluations, not experimental results.