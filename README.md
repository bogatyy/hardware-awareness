# Hardware Awareness Demo (`Aware-Qwen3.5-2B`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bogatyy/hardware-awareness/blob/main/Aware_Qwen3.5_2B.ipynb)

Interactive Google Colab demo for [`ivanbogatyy/Aware-Qwen3.5-2B`](https://huggingface.co/ivanbogatyy/Aware-Qwen3.5-2B) — a fine-tuned `Qwen/Qwen3.5-2B` model that identifies the chip running its forward pass (**Intel Xeon CPU, AMD EPYC CPU, NVIDIA T4, L4, A100, H100, G4 Blackwell, or Google Cloud TPU v5e-1**) purely from its own weights and floating-point arithmetic, with zero system prompts, zero tools, and zero hardware info in the input.

- **Colab Notebook:** https://colab.research.google.com/github/bogatyy/hardware-awareness/blob/main/Aware_Qwen3.5_2B.ipynb
- **Model Weights:** https://huggingface.co/ivanbogatyy/Aware-Qwen3.5-2B
