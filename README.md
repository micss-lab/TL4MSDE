# TL4MDE

This repository accompanies the paper *An Empirical Evaluation of Transfer Learning-Based Semantic Embeddings for Conceptual Models in MDSE*. It contains the experimental notebooks, input datasets, embedding files, and available results used to evaluate textual representations of UML class diagrams and Ecore metamodels.

## Repository structure

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Directory                                                                                             Description
  ----------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [ablation_study](ablation_study/)                                                                     Comparison of raw model serializations and two textual templates using BERT, SBERT, and Qwen3. Includes tokenization analysis, embedding generation, classification, and experiment results.

  [WordE4MDE](WordE4MDE/)                                                                               Evaluation of domain-specific GloVe and Skip-gram embeddings through classification and clustering.

  [main_Experiments/Classification](main_Experiments/Classification/)                                   Supervised evaluation of model embeddings using seven classifiers. Includes embedding files and classification results.

  [main_Experiments/Clustering](main_Experiments/Clustering/)                                           Unsupervised evaluation using K-means, agglomerative clustering, Gaussian mixture models, and HDBSCAN.

  [main_Experiments/Model_Influence_Analysis](main_Experiments/Model_Influence_Analysis/)               Model-level influence analysis based on classifier confidence and classification performance across domains.

  [main_Experiments/Element_Influence](main_Experiments/Element_Influence/)                             Element removal, Shapley attribution, held-out validation, and element recurrence analysis.

  [main_Experiments/Model_Size_Complexity_Analysis](main_Experiments/Model_Size_Complexity_Analysis/)   Analysis of classification performance with respect to model size, structural complexity, and cross-reference density.

  [main_Experiments/Computational_Cost_Analysis](main_Experiments/Computational_Cost_Analysis/)         Measurement of embedding generation time, with recorded runtime results and experimental environment information.
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Running the experiments

The notebooks are intended for execution in Google Colab. Download the files from the relevant experiment directory, open the notebook in Colab, and run its cells in order. Upload the requested input files when prompted and install the dependencies specified in the notebook. A GPU runtime is recommended for transformer-based embedding generation.

For the ablation study, follow the numbered notebooks in `ablation_study/Code`, using the datasets and split files in `ablation_study/Data`. For WordE4MDE, run the embedding generation notebook before the classification and clustering notebooks, or use the supplied embedding files directly.

The main classification and clustering experiments use the supplied embedding spreadsheets. The model influence analysis also uses `results_master_CLEAN.xlsx` for the domain-level analysis. The element influence experiment uses `R3_3_results.zip` to recover the data split used in the model size and complexity experiment.

## Data and results

Input files are stored with their respective experiments to preserve the dataset versions and filenames used by the notebooks. Files with similar names in different directories should not be assumed to be interchangeable.

Available numerical results are provided as Excel workbooks or ZIP archives. The ablation study also includes an experiment manifest. The computational cost experiment provides a separate record of the execution environment, since runtime measurements depend on hardware and software configurations.

The supplied textual datasets and embedding files allow the experiments to start from prepared inputs. The repository does not include the complete original dataset preprocessing pipeline. Consequently, reproducing the experiments from these inputs is distinct from reconstructing the dataset from the original model repository.
