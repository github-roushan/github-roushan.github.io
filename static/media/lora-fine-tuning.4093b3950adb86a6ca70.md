# Fine-Tuning Small Language Models with LoRA and QLoRA

Low-Rank Adaptation (LoRA) enables fine-tuning 7B and 8B parameter models on consumer-grade hardware by freezing pretrained weights and injecting low-rank decomposition matrices.

## Mathematical Formulation

Instead of updating all weight parameters $W_0 \in \mathbb{R}^{d \times k}$, LoRA decomposes the weight update $\Delta W$ into two low-rank matrices:

$$W = W_0 + \Delta W = W_0 + B \cdot A$$

where $B \in \mathbb{R}^{d \times r}$, $A \in \mathbb{R}^{r \times k}$, and rank $r \ll \min(d, k)$.

## Practical Training Pipeline

```python
from peft import LoraConfig, get_peft_model
import torch

config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "v_proj", "k_proj", "o_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

model = get_peft_model(base_model, config)
model.print_trainable_parameters()
# trainable params: 13,631,488 || all params: 6,738,415,616 || trainable%: 0.202%
```

## Results & Insights
- Only **0.2%** of parameters need gradients computed.
- Zero latency penalty at inference time because $B \cdot A$ can be permanently merged back into $W_0$ for production deployment!
