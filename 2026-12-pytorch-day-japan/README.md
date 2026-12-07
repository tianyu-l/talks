# TorchTitan for Post-Training: RL, Multimodal, and Small Open Models

Tianyu Liu, PyTorch (Meta) · PyTorch Day Japan 2026, Sovereign AI track · Dec 10, 2026

- [Slides (English, with Japanese headlines)](slides_en.pdf)
- [スライド（日本語版）](slides_ja.pdf)

Most teams don't train from scratch: they take an open checkpoint and continue pretraining, fine-tune and run
RL on it. [TorchTitan](https://github.com/pytorch/torchtitan) is PyTorch's native stack for all of these steps,
with one model definition from Hugging Face checkpoint to RL. This talk shows what that buys you: agentic RL
where the trainer and the vLLM or SGLang engine run the same model code; LoRA, activation offload and
MXFP8/NVFP4 training that fit an 816B model on an 8-GPU trainer; vision and audio models in the same loop,
ending with multimodal LoRA RL on medical images. It closes with the other end of the scale, Megatron-level
speed and a one-GPU way to plan 512-GPU runs, on whatever hardware you have.

Everything shown is open source at [github.com/pytorch/torchtitan](https://github.com/pytorch/torchtitan),
with recipes in [`torchtitan_recipes/`](https://github.com/pytorch/torchtitan/tree/main/torchtitan_recipes).
