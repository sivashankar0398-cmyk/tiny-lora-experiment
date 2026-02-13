# TinyLoRA-Style Low-Dimensional Reasoning Adaptation

Inspired by the paper  
**“Learning to Reason in 13 Parameters”**  
https://arxiv.org/abs/2602.04118  

This project explores whether reasoning behavior in a 1.5B language model can be influenced using an extremely low-dimensional parameter update.

---

## 🔬 Motivation

The TinyLoRA paper proposes that reasoning updates may lie in a surprisingly low-dimensional subspace.

Instead of training thousands (or more) LoRA parameters, this experiment implements a structured low-dimensional adapter from scratch to test that hypothesis at small scale.

---

## ⚙️ Method

Rather than using standard LoRA, this implementation:

- Freezes the entire backbone model
- Injects fixed random projection matrices **P** and **Q**
- Trains only a small vector **v** (dimension = 4 per module)
- Total trainable parameters: **112**

The update rule is:

ΔW = P · diag(v) · Q

This constrains adaptation to a structured low-dimensional subspace.

---

## 🧪 Experimental Setup

- Model: Qwen2.5-1.5B-Instruct
- Dataset: GSM8K (subset)
- Trainable parameters: 112
- Training: Supervised fine-tuning (3 epochs)
- Hardware: Google Colab (T4 GPU)

---

## 📊 Results (GSM8K Subset)

| Model | Accuracy |
|--------|----------|
| Base | 2% |
| Standard LoRA (~136K params) | 4% |
| TinyLoRA (112 params) | 8% |

TinyLoRA achieved higher accuracy while using ~1,200× fewer trainable parameters than standard LoRA in this setup.

---

## 📈 Accuracy vs Parameter Count

This experiment compares performance against parameter count (log scale):

*(Insert plot image here if available)*

---

## 🧠 Key Insight

In this small-scale experiment, a structured 112-parameter update was sufficient to meaningfully influence reasoning behavior.

This provides preliminary support for the hypothesis that reasoning adaptation may lie in a low-dimensional subspace.

---

## 🚀 Future Work

- Scaling to larger backbones (3B / 7B)
- Reinforcement learning fine-tuning
- Testing across additional reasoning datasets
- Studying intrinsic dimension scaling

---

## ⚠️ Disclaimer

This is a small-scale reproduction experiment and does not claim to replicate the full results of the original paper.
