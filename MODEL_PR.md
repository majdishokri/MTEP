SANAD Qmine is an English dense retriever fine-tuned from BGE-large on **SciFact train**. The public revision `eb9c705837149b65dc4793b8a80e356333996520` achieved **0.87284 nDCG@10 on SciFact test** under MTEB 2.27.22. All 28 applicable text mock checks passed. [Model card and public weights](https://huggingface.co/MajdiA/SANAD-Qmine).

### Model checklist

- [x] ModelMeta fields have been filled to the extent possible.
- [x] The model can be loaded using `mteb.get_model(model_name, revision)` and `mteb.get_model_meta(model_name, revision)` with the proposed entry installed.
- [x] The implementation was tested on SciFact and the text mock tasks.
- [x] The weights are publicly downloadable.
- [ ] Original paper reproduction (not applicable).