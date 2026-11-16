# Ablation study: textual representations of conceptual models

This directory contains the notebooks, datasets, and classification results used to compare three ways of representing UML class diagrams and Ecore metamodels as text. The study examines whether the choice of input representation affects downstream classification performance.

## Data and experiments

The dataset contains 2,317 models from 34 domain categories. Each model is available in three forms: raw XML, Enhanced Template 1, and Enhanced Template 2. The experiments use BERT (`bert-base-uncased`), SBERT (`sentence-transformers/all-MiniLM-L6-v2`), and Qwen3 (`Qwen/Qwen3-Embedding-8B`). Seven classifiers are evaluated for each of the nine embedding–representation combinations, giving 63 configurations.

The data files are in `data/`. The three representation archives are `2317-raw_models.zip`, `2317_Template_1_Enhanced.zip`, and `2317_Template_2_Enhanced.zip`. The file `Train_Test_Split.zip` contains the split used in the experiments (1,853 training and 464 test models). Use this same split for every configuration.

## Notebooks

The notebooks are in `code/`:

- `01_Tokenization_Audit.ipynb` examines tokenization and input lengths. It is not required to rerun classification.
- `02_BERT_Embeddings.ipynb` generates BERT embeddings.
- `03_SBERT_Embeddings.ipynb` generates SBERT embeddings.
- `04_Qwen3_Embeddings.ipynb` generates Qwen3 embeddings.
- `05_Classification.ipynb` runs the classifiers and produces the evaluation reports.

To rerun the experiments, open the embedding notebooks in Google Colab, provide the corresponding data archives, and generate embeddings for all three representations. Keep the supplied train/test split and model order unchanged. Then set the input paths in the classification notebook to the generated embeddings and run it. A GPU runtime is recommended for embedding generation.

The notebooks were developed for Colab. Their file paths may need adjustment in another environment, and differences in package versions, GPU hardware, or model revisions may affect the numerical results.

## Results

The summary is available in `results/All_Classifiers_Results.xlsx`. Run settings are recorded in `results/Experiment_Manifest.json`, and the `results/Experiments/` directory contains the individual experiment reports, including cross-validation results, test metrics, confusion matrices, per-class metrics, and predictions.

**Qwen3 configuration:** The supplied classification notebook refers to embeddings generated in a BF16 output directory, while `04_Qwen3_Embeddings.ipynb` uses 4-bit NF4 loading. These settings should not be treated as equivalent. Check the recorded configuration and use the matching embedding-generation procedure before attempting an exact reproduction of the reported Qwen3 results.

This study reports classification results only. Other model-management applications are outside the scope of these experiments.

