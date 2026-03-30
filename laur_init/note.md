# Laur Init

1. 做好代码管理，从areal fork然后apply我的pr。**尽量不要在AReaL仓库下写自己的训练脚本，因为你不可能把脚本推到官方仓库里**
2. 训练设置：dpsk 1.5B distill, dapo-math-17k数据集
3. 首先跑通lora的各种初始化方法
4. 先把baseline做solid，然后再研究新的方法

This note records the plan and progress of the LoRA Init project.

---

## Plan

### Step 1: "Light Up" Base & LoRA Example Using Areal (1 day)

- **Data Recipe**
  1. **Areal Example:** `qwen2.5-1.5b-ins` + GSM8K (train & eval)
  2. **PERL:** `DeepSeek-R1-Distill-Qwen-1.5B/7B` + DAPO (train) + AIME / etc.
  3. `qwen3-8b-base-sft` + DAPO + AIME
- **Eval:** Load from MikaEval

### Step 2: Reconstruct PEFT Methods on Areal (1-2 days)

- Copy & adapt from PEFT library

### Step 3: Implement MiLoRA++ on Areal (1-2 days)

---

## Progress

> _To be updated._
