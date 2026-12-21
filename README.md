# Secure AI Agents with Guardrails

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Pickl-AI-Official/ai-agents-03-secure-agents-guardrails/blob/main/ai-agents-03-secure-agents-guardrails.ipynb)

Part of the **Pickl.ai AI Agents Workshop**. One notebook, one idea, runs end to end on a free Colab GPU.

## What you will learn
- Three defence layers: input guardrail, tool-level authorization, output guardrail
- Why a blocklist alone is not enough
- How to test each layer on its own

## Requirements
- A Google account and a free Colab **T4 GPU** (`Runtime > Change runtime type > T4 GPU`)
- No API key and no registration
- Libraries (installed by the first cell): `smolagents[transformers]`, `accelerate`
- Model: [`HuggingFaceTB/SmolLM2-1.7B-Instruct`](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct), downloaded automatically

## How to run
1. Click the **Open In Colab** badge above.
2. Select a T4 GPU runtime.
3. Run the cells from top to bottom. The model download takes a few minutes the first time.

## Files
| File | Purpose |
|---|---|
| `ai-agents-03-secure-agents-guardrails.ipynb` | The complete notebook with saved outputs |

## Notes
- Small models make mistakes. Your outputs may differ slightly from the saved ones.
- Check the licences of the model and libraries before commercial use.

## About
Built by [Pickl.ai](https://pickl.ai).
