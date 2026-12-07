Relevant Work (Cont'd) : Decomposed Prompt Tuning (DePT) [2]
Shi and Lipani · ICLR 2024Parameter	Description
System Model	Pretrained T5, GPT-2 and Llama-2 architectures
Dataset	GLUE, SuperGLUE, MRQA, VQA, MSCOCO and others
Method	Decomposes soft prompts into shorter prompts and two low-rank matrices.
Evaluation Metrics	Accuracy, F1-score, CIDEr, training time, memory usage
Contribution	Saves over 20% of training time and memory compared with conventional prompt-tuning on T5-Base.
Research Gap	Additional hyperparameters, sequence-length dependency and no explicit instance-aware capsule design.

Relevant Work (Cont'd) : Class-adaptive Prompt Tuning (CaPT) [3]
Zhang et al. · IJCV 2026Parameter	Description
System Model	CLIP, Word2Vec and lightweight Meta-Net
Dataset	11 datasets, including ImageNet, OxfordPets, Caltech101 and EuroSAT
Method	Generates dynamic prompts conditioned on textual class information.
Evaluation Metrics	Base Accuracy, New Accuracy, Harmonic Mean Accuracy
Contribution	DeCaPT improves the balance between base-class accuracy and unseen-class generalization.
Research Gap	Classification-oriented, dependent on class information and not evaluated for image-to-text generation.

Relevant Work (Cont'd) : PAELLA [4]
Ramos et al. · NAACL Findings 2024Parameter	Description
System Model	Frozen CLIP vision encoder, mapping network and XGLM multilingual decoder
Dataset	COCO, COCO-35L, Crossmodal-3600 (36 languages, including Bangla)
Method	Retrieval-augmented multilingual image captioning using cross-attention.
Evaluation Metrics	CIDEr, trainable parameters, training data size
Contribution	Efficient multilingual caption generation with only 34M trainable parameters.
Research Gap	Relies on retrieved captions and machine-translated data; lacks capsule-based prompt adaptation.

Relevant Work (Cont'd) : ViPCap [5]
Kim et al. · AAAI 2025Parameter	Description
System Model	CLIP vision encoder, visual prompt module and GPT-2 decoder
Dataset	MSCOCO, Flickr30k, NoCaps
Method	Converts retrieved textual information into visual prompts using Gaussian sampling and feature fusion.
Evaluation Metrics	BLEU-4, METEOR, CIDEr, SPICE
Contribution	Achieves 122.9 CIDEr on MSCOCO with 14M trainable parameters.
Research Gap	Depends on external caption retrieval; lacks single-vector capsule prompting and Bangla caption evaluation.