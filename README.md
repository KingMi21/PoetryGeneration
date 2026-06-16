# Poetry Generation in the Style of Mayakovsky and Brodsky

Fine-tuning ruGPT-3 medium to generate quatrains in the style of Vladimir Mayakovsky and Joseph Brodsky.

## Requirements
- Python 3.10+
- transformers
- datasets
- torch
- numpy
- matplotlib

## Dataset
- Mayakovsky: 1,000 poems from AnyaSchen/russian_poetry_with_keywords
- Brodsky: 596 poems from vicemik/brodsky-poetry
- Preprocessed into 10,599 quatrains (4-line stanzas)

## How to use
1. Open main.ipynb in Jupyter/Colab
2. Run all cells sequentially
3. Model will train for about 1 hour on GPU
4. Use generate_quatrain("mayakovsky") or generate_quatrain("brodsky")

## Results
- Validation Loss: 3.437
- Perplexity: 31.09
- Best epoch: 2 (out of 3)

## Architecture
- Model: ruGPT-3 medium (355M parameters, 12 layers, 768 embedding size)
- Tokenizer: BPE (Byte Pair Encoding)
- Format: safetensors (bypasses CVE-2025-32434)

## Training parameters
- Learning rate: 2x10^-5
- Weight decay: 0.1
- Batch size: 4
- Scheduler: Cosine
- FP16: Enabled

## Example output

Mayakovsky style:
В эту минуту он не хочет ни пить, ни есть.
Он видит только море и берег.
И вот уже его душа в теле,
и сердце бьется как сумасшедшее!

Brodsky style:
Я люблю тебя,
как старый солдат — шинель.
Ты помнишь ли меня?
Помнишь ли ты, как мы в бою