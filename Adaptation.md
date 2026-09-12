# ⚙️ Adaptation & Tuning

How do we change a model's behavior? We have two primary paths: **In-Context Learning** and **Parameter Updates**.

## 1. Prompting (In-Context Learning)
This is the act of giving the model instructions or examples *within the prompt*.
- **Zero-Shot**: "Summarize this."
- **Few-Shot**: "Here are 3 examples of how to summarize. Now do this one."
- **Pros**: Instant, no cost.
- **Cons**: Temporary; consumes context window space.

## 2. Training (Parameter Updates)
Training actually changes the weights of the neural network.

### The Training Pipeline:
1. **Pre-training**: Learning the entire internet (Base Model).
2. **SFT (Supervised Fine-Tuning)**: Learning how to follow instructions (Instruction Model).
3. **RLHF (Alignment)**: Learning human preferences (Chat Model).

## 3. PEFT & LoRA
**Parameter-Efficient Fine-Tuning (PEFT)** allows us to tune models on consumer hardware.

**LoRA (Low-Rank Adaptation)**:
Instead of updating all 70 Billion parameters, we freeze the base model and train a tiny "Adapter" (a few million parameters).
- **Benefit**: Fast training, low VRAM usage, and "pluggable" weights.

---
[Next: RAG & Vector DBs](RAG)
