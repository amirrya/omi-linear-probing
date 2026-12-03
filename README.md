# Adapting a Pretrained ECG Foundation Model to Occlusion Myocardial Infarction Defined by Coronary Angiography

Code and result tables for the article of the same title by Amirreza Yaghoobi.

The study asks how many angiography-labeled ECGs are needed to detect occlusion myocardial infarction (OMI) when a pretrained ECG foundation model is reused. A linear classifier is trained on frozen ECGFounder features with nested patient-level subsets (1% to 100% of the training data, 10 sampling seeds) and compared with the same network trained from random initialization and with the fully fine-tuned pretrained network. PTB-XL is used for a secondary comparison.

## Contents

| File or folder | Content |
|---|---|
| `notebook.ipynb` | The complete analysis, with the cell outputs of the run that produced the results in the article |
| `kernel-metadata.json` | Settings for running the notebook with the Kaggle command-line tool |
| `requirements.txt` | Package versions of that run |
| `results/paper_tables.md` | The tables in the format of the article |
| `results/results_summary.json` | The numerical results in one file |
| `results/tables/` | The individual result tables (CSV and JSON) |
| `LICENSE` | MIT license for the code |

All files in `results/` were written by the notebook, with one exception. `results/tables/official_test_platform.json` holds the scores that the evaluation platform of the dataset authors returned for the prediction files written by the notebook. The labels of the official test set are hidden, so these scores cannot be recalculated from the notebook alone.

## Running the notebook

The notebook downloads the data and the pretrained weights itself and runs from start to finish in about four hours on a Kaggle T4 GPU.

On Kaggle:

1. Import `notebook.ipynb`, or replace the user name in the `id` field of `kernel-metadata.json` with your own and run `kaggle kernels push`.
2. Select the T4 GPU and switch on internet access.
3. Run all cells. Predictions, tables and figures are written to `/kaggle/working/results`.

On another machine with a CUDA GPU, install the packages in `requirements.txt`, set `RUN_COMPUTE = True` in the first code cell and adjust the paths in the same cell. The training runs use deterministic settings, but small numerical differences are possible on other hardware or with other package versions.

Setting `SMOKE = True` in the first code cell gives a short test run on a small part of the data.

## Data and pretrained weights

The data and weights are not part of this repository. They keep their own licenses, which are not affected by the license of the code:

| Resource | Source | License |
|---|---|---|
| Chongqing acute coronary syndrome ECG dataset | [Figshare, article 29925314](https://doi.org/10.6084/m9.figshare.29925314) | CC0 |
| PTB-XL 1.0.3 | [PhysioNet](https://physionet.org/content/ptb-xl/1.0.3/) | CC BY 4.0 |
| ECGFounder code and 12-lead weights | [GitHub](https://github.com/PKUDigitalHealth/ECGFounder) and [Hugging Face](https://huggingface.co/PKUDigitalHealth/ECGFounder) | MIT, as stated by their authors |

Please cite the original publications of these resources when you use them.

## License

The code in this repository is released under the MIT license (see `LICENSE`).

The models are research code. They have not been validated for clinical use.
