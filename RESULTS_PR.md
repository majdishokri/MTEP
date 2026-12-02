SANAD Qmine is an English dense retriever fine-tuned from BGE-large on **SciFact train**. The public revision `eb9c705837149b65dc4793b8a80e356333996520` achieved **0.87284 nDCG@10 on SciFact test** under MTEB 2.27.22. All 28 applicable text mock checks passed. [Model card and public weights](https://huggingface.co/MajdiA/SANAD-Qmine).

Dense single-stage retrieval used cosine similarity, 512 tokens, and batch size 16. Nine targeted results-repository checks passed locally with the proposed model definition installed.

### Checklist

- [x] My model has a model sheet, report, or similar
- [ ] My model has a reference implementation in [`mteb/models/model_implementations/`](https://github.com/embeddings-benchmark/mteb/tree/main/mteb/models/model_implementations), this can be as an API. Instruction on how to add a model can be found [here](https://embeddings-benchmark.github.io/mteb/contributing/adding_a_model/) 
  - [x] No, but there is an existing PR: https://github.com/embeddings-benchmark/mteb/pull/6057
- [x] The results submitted are obtained using the reference implementation
- [x] My model is available, either as a publicly accessible API or publicly on e.g., Huggingface
- [x] I *solemnly swear* that for all results submitted I have not trained on the evaluation dataset including training splits. If I have, I have disclosed it clearly.

