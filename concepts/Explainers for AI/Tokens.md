---
site_uuid: d0c1d56b-4d89-4e63-9615-036aae33266f
title: Tokens
site_visibility: public
date_modified: 2026-12-03
date_created: 2025-03-30
tags:
  - AI-Toolkit
  - Explainers
  - AI-Model-APIs
  - API-Gateways
for_clients:
  - FullStackVC
  - Lossless
cf_last_run: 2026-12-03T01:26:56.040Z
cf_last_run_model: Perplexity sonar-pro
aliases:
  - Tokenization
---

https://youtube.com/shorts/P-mv2hQc43E?is=2B7ozOI4gSR4tfhO

# Defining and Describing Tokens (in AI)

![Diagram showing raw text split into subword tokens, mapped to token IDs, processed by a transformer, and decoded back into text](https://camo.githubusercontent.com/25995d6d1df55471b832261fcf0704d548d5c681f01d2f7eadf176f9d4699823/68747470733a2f2f70696562616c642e61692f73637265656e73686f742d6c696768742e706e67)

_Tokens are the small, countable units through which modern AI models read, generate, price, and constrain language._

In AI, a token is a discrete unit—such as a character, part of a word, complete word, or punctuation mark—that models use to process text. [^h9u3od] Tokenizers convert character sequences into token IDs, which are then consumed by neural networks or transformers. [^hbm0p5] In English, one token is roughly four characters or 0.75 words, although the ratio varies by language and content. [^d0iucd] Token counts matter because they affect API cost, latency, and whether a prompt and response fit within a model’s context window. [^d0iucd]

```mermaid
flowchart LR
A["Raw text"] --> B["Tokenizer"]
B --> C["Token IDs"]
C --> D["Transformer model"]
D --> E["Generated tokens"]
E --> F["Decoded text"]
```

## Uses in Context

- **Prompting and context management:** Users count tokens to estimate how much input and output a model can process before reaching its context limit. [^d0iucd]
- **API pricing:** Providers commonly bill model usage according to input and output token counts. [^d0iucd]
- **Latency estimation:** Producing more tokens generally requires more generation time. [^d0iucd]
- **Text generation:** Models read and write language as sequences of tokens rather than as undivided documents. [^d0iucd]
- **Embeddings and retrieval:** Embedding models also process text in tokenized chunks. [^3z8p9m]
- **Tokenization analysis:** Researchers study how token boundaries affect multilingual text, rare words, code, and model performance. [^hbm0p5]

## History of Use

### Origins

- The modern NLP use of **subword tokens** is strongly associated with Rico Sennrich, Barry Haddow, and Alexandra Birch’s 2016 paper, *Neural Machine Translation of Rare Words with Subword Units*. [^byamm8] [^nm57lp]
- Their work adapted byte-pair encoding, originally a compression algorithm, into a data-driven method for segmenting text into subword units. [^byamm8]
- The approach addressed a central trade-off: word-level systems faced large vocabularies and unknown words, while character-level systems produced inefficiently long sequences. [^byamm8]

### Evolution

- **2016 — Subword segmentation:** BPE became a practical compromise between word-level and character-level modeling, allowing systems to represent rare or previously unseen words through smaller pieces. [^byamm8]
- **Transformer era — Token IDs as model inputs:** Tokenizers came to encode character sequences into token IDs mapped to substrings, after which transformers performed language modeling over those token sequences. [^hbm0p5]
- **Foundation-model era — Operational resource:** Tokens became not only technical units but also measurable constraints for cost, latency, context capacity, and usage accounting. [^d0iucd] [^1pbzmq]

## Best Real-World Examples

- [Byte-Pair Encoding](https://arxiv.org/abs/1508.07909) — a subword-tokenization method adapted for neural machine translation and later widely used in NLP. [^byamm8] [^nm57lp]
- [SentencePiece](https://github.com/google/sentencepiece) — an open-source tokenizer framework designed to train subword models directly from raw sentences.
- [tiktoken](https://github.com/openai/tiktoken) — an open-source tokenizer library that can count tokens without making an API call. [^d0iucd]
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — an interactive tool for inspecting how strings are divided into tokens. [^d0iucd] [^2b5yca]
- [BPE-dropout](https://arxiv.org/abs/1910.13267) — a research method that introduces stochasticity into subword segmentation to improve robustness.
- [Unigram language-model tokenization](https://github.com/google/sentencepiece) — an alternative subword approach used in tokenizer research and open-source NLP tooling. [^hbm0p5]
- [Tokenization analysis](https://papers.neurips.cc/paper_files/paper/2024/file/724afcaae4ae92a9220a077ffe80088d-Paper-Conference.pdf) — research examining how tokenizer design influences transformer behavior and efficiency. [^hbm0p5]

## Case Studies

Sennrich, Haddow, and Birch introduced subword segmentation to neural machine translation in 2016 to address rare and unknown words. [^byamm8] [^nm57lp] Their method began with small units and merged frequent adjacent pairs until reaching a target vocabulary size, allowing a system to represent familiar words efficiently while decomposing uncommon words into reusable pieces. [^nm57lp] The case shows that tokenization was not merely an implementation detail: it was a modeling strategy for balancing vocabulary size, sequence length, and coverage.

Open-source tokenizer tooling later made token behavior inspectable and operationally useful. The `tiktoken` library, for example, allows developers to count tokens locally rather than sending text to an API. [^d0iucd] Interactive tokenizers similarly expose how a particular encoding splits text into pieces, making otherwise invisible boundaries visible to developers. [^2b5yca] This changed tokens from an abstract property of language models into a practical unit for prompt budgeting, cost estimation, debugging, and context-window planning.

In contemporary foundation-model systems, token accounting connects model behavior to infrastructure economics. Input and output tokens contribute to usage totals; larger token sequences can increase cost and generation time; and both must fit within a model’s context window. [^d0iucd] Research on “AI tokenomics” extends this idea by treating tokens as resources that can be “generated, consumed, valued, allocated, and optimized” within AI ecosystems. [^1pbzmq] The broader lesson is that token design influences not only linguistic representation but also model efficiency, user experience, and the economics of deploying AI.


***

# Sources

[^d0iucd]: [developers.openai.com](https://developers.openai.com/). [Advanced usage | OpenAI API](https://developers.openai.com/api/docs/guides/advanced-usage). Updated: 2026, Nov 26. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^h9u3od]: 2026, Nov 29. [help.openai.com](https://help.openai.com/). [What are tokens and how to count them?](https://help.openai.com/en/articles/4936856-what-aretokens-and-how-to-count-them). Updated: 2026, Dec 02. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^3z8p9m]: [developers.openai.com](https://developers.openai.com/). [Key concepts](https://developers.openai.com/api/docs/concepts). Updated: 2026, Nov 18. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^byamm8]: 2026, Jul 03. [cl.uzh.ch](https://www.cl.uzh.ch/). [Research Blog: 10 years of Byte-Pair Encoding Tokenization](https://www.cl.uzh.ch/de/about-us/news/10y-bpe.html). Updated: 2026, Dec 01. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^1pbzmq]: [arxiv.org](https://arxiv.org/). [The Economics of Tokens, Computation, and Pricing in Foundation Models](https://arxiv.org/html/2606.24616v1). Updated: 2026, Nov 01. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[6]: [developers.openai.com](https://developers.openai.com/). [developers.openai.com](https://developers.openai.com/api/docs/guides/advanced-usage.md). Updated: 2026, Nov 26. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^nm57lp]: [bnaskrecki.faculty.wmi.amu.edu.pl](https://bnaskrecki.faculty.wmi.amu.edu.pl/). [Chapter 42: Tokenizers](https://bnaskrecki.faculty.wmi.amu.edu.pl/nnets/_build/html/part12_pretraining/ch42_tokenizers.html). Updated: 2026, Oct 27. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^hbm0p5]: [papers.neurips.cc](https://papers.neurips.cc/). [An Analysis of Tokenization: Transformers under](https://papers.neurips.cc/paper_files/paper/2024/file/724afcaae4ae92a9220a077ffe80088d-Paper-Conference.pdf). Updated: 2026, Oct 19. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^2b5yca]: [platform.openai.com](https://platform.openai.com/). [Tokenizer - OpenAI API](https://platform.openai.com/tokenizer?.csv). Updated: 2026, Nov 14. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[10]: [developers.openai.com](https://developers.openai.com/). [developers.openai.com](https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken.md). Updated: 2026, Oct 09. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
