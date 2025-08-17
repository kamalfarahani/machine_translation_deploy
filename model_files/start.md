# Getting Started with LLaMAf

## Prerequisites

1. **Install Ollama**: Visit <https://ollama.com/> and install Ollama
2. **Model Access**: The model is available at <https://huggingface.co/LLaMAfo/AyaF10>

## Setup Instructions

### Manual Download

If you encounter login issues or difficulties pulling directly from Ollama:

1. **Download the model**: <https://huggingface.co/LLaMAfo/AyaF10/blob/main/aya10_q4_k_m.gguf>

2. **Edit the Modelfile**: Update the `FROM` line in `Modelfile` to point to your local file: 

```bash
FROM ./aya10_q4_k_m.gguf
```

3. **Create the model**: Use the following command to create the model:

```bash
ollama create aya-persian-translate:v1 -f Modelfile
```
