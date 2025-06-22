RAI supports a wide range of LLM providers, allowing you to choose the best model for your specific use case. Here is a comprehensive list of all supported providers:

## Anthropic
- **Provider Name:** `anthropic`
- **Popular Models:** Claude-3.5-Sonnet, Claude-3-Opus, Claude-3-Haiku

## AWS
- **Provider Name:** `aws`
- **Popular Models:** Claude 3 Sonnet, Claude 3 Haiku, Titan Text

## Azure
- **Provider Name:** `azure`
- **Popular Models:** GPT-4, GPT-3.5-Turbo, Claude models

## Cohere
- **Provider Name:** `cohere`
- **Popular Models:** Command, Command Light, Aya

## DeepInfra
- **Provider Name:** `deepinfra`
- **Popular Models:** Various open-source models

## DeepSeek
- **Provider Name:** `deepseek`
- **Popular Models:** DeepSeek Coder, DeepSeek Chat

## Fireworks
- **Provider Name:** `fireworks`
- **Popular Models:** Llama 3, CodeLlama, Mixtral

## Google (Gemini)
- **Provider Name:** `gemini`
- **Popular Models:** Gemini 2.0 Pro, Gemini 2.0 Flash, Gemini 1.5 Pro

## Groq
- **Provider Name:** `groq`
- **Popular Models:** Llama 3, Mixtral, Gemma

## Hugging Face
- **Provider Name:** `huggingface`
- **Popular Models:** Various open-source models

## IBM
- **Provider Name:** `ibm`
- **Popular Models:** Watson AI models

## InternLM
- **Provider Name:** `internlm`
- **Popular Models:** InternLM2, InternLM2-Chat

## LiteLLM
- **Provider Name:** `litellm`
- **Popular Models:** Unified interface for multiple providers

## LMStudio
- **Provider Name:** `lmstudio`
- **Popular Models:** Local model inference

## Meta (LLaMA)
- **Provider Name:** `meta`
- **Popular Models:** Llama 3, Llama 2

## Mistral
- **Provider Name:** `mistral`
- **Popular Models:** Mistral 7B, Mixtral 8x7B, Mistral Large

## NVIDIA
- **Provider Name:** `nvidia`
- **Popular Models:** Nemotron, various NVIDIA models

## Ollama
- **Provider Name:** `ollama`
- **Popular Models:** Llama 3, CodeLlama, Mistral

## OpenAI
- **Provider Name:** `openai`
- **Popular Models:** GPT-4, GPT-3.5-Turbo, GPT-4 Turbo

## OpenRouter
- **Provider Name:** `openrouter`
- **Popular Models:** Unified access to multiple providers

## Perplexity
- **Provider Name:** `perplexity`
- **Popular Models:** Perplexity models

## SambaNova
- **Provider Name:** `sambanova`
- **Popular Models:** SambaNova models

## Together.ai
- **Provider Name:** `together`
- **Popular Models:** Llama 3, CodeLlama, Mixtral

## xAI
- **Provider Name:** `xai`
- **Popular Models:** Grok models


## Configuration Example

To use any of these providers in your RAI configuration, specify the provider name in the `model` field:

```yaml
agents:
  - name: "my_agent"
    model: "openai"  # or "gemini", "anthropic", etc.
    model-id: "gpt-4"  # specific model ID for the provider
    apikey: "your-api-key-here"
    # ... other configuration
```

## Getting API Keys

Most providers require an API key for authentication. You can typically obtain these from the provider's official website:

- **OpenAI:** [platform.openai.com](https://platform.openai.com)
- **Anthropic:** [console.anthropic.com](https://console.anthropic.com)
- **Google:** [makersuite.google.com](https://makersuite.google.com)
- **Groq:** [console.groq.com](https://console.groq.com)
- **And others:** Check each provider's official documentation

## Cost Considerations

Different providers have varying pricing models:
- **OpenAI:** Pay-per-token with different rates for input/output
- **Anthropic:** Similar token-based pricing
- **Groq:** Fast inference with competitive pricing
- **Local models (Ollama, LMStudio):** No API costs, but requires local resources

Choose your provider based on your specific needs for speed, cost, and capabilities. 