# Fine-Tuning Strategy

Three distinct model roles, all derived from FunctionGemma 270M:

## 1. Threat Classifier

Fine-tuned on labelled conversation datasets (Thorn/NCMEC grooming corpora, Kaggle toxic conversation datasets, Stanford online harassment data). Classifies individual messages/screen content as safe, concerning, or dangerous. This is the fast, per-event filter.

## 2. Pattern Reasoner

Operates on conversation windows (not single messages). Detects escalation patterns over time: unknown adult + late-night contact + secrecy requests + location questions accumulating over days/weeks. Input is a structured summary of recent interactions; output is a threat escalation score with reasoning. This may be a separate lightweight model (LSTM or small transformer) rather than a FunctionGemma variant, depending on context window constraints.

## 3. Educational Explainer

Takes a detected threat classification and generates age-appropriate guidance for the child. "This person is asking you to keep your conversations secret from your parents. Here's why that can be a warning sign." This is the most tonally sensitive component and requires careful prompt engineering and human review of outputs.

## Tooling

| Tool | Purpose |
|------|---------|
| HuggingFace Transformers | Model loading, tokenisation, training loop |
| Unsloth | LoRA adapter training — reduces GPU memory requirements for fine-tuning |
| LiteRT conversion tools | Export fine-tuned model to `.litertlm` format for on-device deployment |
| Public datasets | Thorn/NCMEC grooming corpora, Kaggle toxic conversations, Stanford online harassment |
