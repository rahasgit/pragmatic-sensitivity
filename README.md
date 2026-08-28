# Does Sensitivity to Pragmatic Norms Emerge with More Parameters, More Data, or More Conversations?

This model has been trained as part of our research paper, **Does Sensitivity to Pragmatic Norms Emerge with More Parameters, More Data, or More Conversations?** accepted for EMNLP Main 2026. 
For details on the model architecture, training procedure, data preprocessing, and evaluation, please see our paper (link to be added soon).

**Authors: Raha Askri, Judith Sieker, Valerio Basile, Sina Zarriess**

## Model
For this paper, we ran 3 evaluation experiments. In the third experiment, we trained 160M parameter pythia  models (Biderman et al., 2023) from scratch on 12.5M tokens (circa 10M words) to see whether training on conversational or non-conversational data makes a difference on the pragmatic competence of a model.
The training shared here code was taken from HuggingFace’s causal language modeling pipeline (Wolf et al., 2020).
Training was done for 2 epochs, with a maximum sequence length of 2048 tokens, a learning rate of 1e-4, and an effective batch size of 4. The trained models can be found on [this](https://huggingface.co/collections/rahaaskari/conversational-and-non-conversational-pythia-models) Huggingface Collection.

## Training Data
As we made use of existing corpora, **we do not redistribute the data**. However, we share our scripts for extracting and filtering the corpora for reproducibility purposes (files named "train_data_[type]". 
Attention: The codes assume that you have already downloaded the corresponding corpora locally. 
For more information regarding the sources and how to access them, please visit the datacards of each corresponding model on [this](https://huggingface.co/collections/rahaaskari/conversational-and-non-conversational-pythia-models) Huggingface Collection.

## Evaluation
The pragmatic evaluation done in the paper is based on our previous work (Askari et al., 2025) on BabyLMs. The evaluation dataset can be found on [Huggingface](https://huggingface.co/datasets/rahaaskari/gricean_baby) while the script for evaluation is [here](https://github.com/rahasgit/gricean-evaluation). 

## Results
We share the results of three experiments for anyone interested in further analysis. The "results_pretrained" file is from evaluation of 6 pretrained pythia models with the same training data but varying sizes; "results_checkpoints_[parameter size]" files are from evaluation of 18 checkpoints of the previous pretrained models; "results_trained_from_scratch" shows the scores of the models that shared the same architecture and size but were trained on different data types. 

## References
Askari, R., Zarrieß, S., Alacam, Ö., & Sieker, J. (2025, November). Are BabyLMs deaf to Gricean maxims? a pragmatic evaluation of sample-efficient language models. In Proceedings of the first babyLM workshop (pp. 52-65).

Biderman, S., Schoelkopf, H., Anthony, Q. G., Bradley, H., O’Brien, K., Hallahan, E., ... & Van Der Wal, O. (2023, July). Pythia: A suite for analyzing large language models across training and scaling. In International conference on machine learning (pp. 2397-2430). PMLR.

Wolf, T., Debut, L., Sanh, V., Chaumond, J., Delangue, C., Moi, A., Cistac, P., Rault, T., Louf, R., Funtowicz, M., Davison, J., Shleifer, S., von Platen, P., Ma, C., Jernite, Y., Plu, J., Xu, C., Le Scao, T., Gugger, S., Drame, M., Lhoest, Q., & Rush, A. (2020). Transformers: State-of-the-art natural language processing. In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing: System Demonstrations (pp. 38–45). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-demos.6

## Citation

Please cite (bibtex to be added)
