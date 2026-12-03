# Tables of the paper, written by the notebook

## Table 1

Characteristics of the study population

|  | Training | Validation | Internal test | Official hidden test |
|---|---|---|---|---|
| ECGs, n | 12,556 | 2,696 | 2,706 | 1,995 |
| Patients, n | 11,911 | 2,552 | 2,553 | 1,891 |
| ECGs per patient, median (max) | 1 (4) | 1 (4) | 1 (5) | 1 (3) |
| Age, years, mean (SD) | 64.8 (11.1) | 65.0 (10.7) | 64.9 (11.0) | 65.1 (11.1) |
| Female, n (%) | 4,726 (39.7) | 1,068 (41.8) | 1,062 (41.6) | 762 (40.3) |
| OMI, n (%) | 801 (6.4) | 165 (6.1) | 185 (6.8) | withheld |
| STEMI, n (%) | 997 (7.9) | 207 (7.7) | 238 (8.8) | withheld |
| NSTEMI, n (%) | 882 (7.0) | 176 (6.5) | 177 (6.5) | withheld |
| Unstable angina, n (%) | 4,345 (34.6) | 908 (33.7) | 960 (35.5) | withheld |
| Prior PCI, n (%) | 900 (7.2) | 212 (7.9) | 211 (7.8) | withheld |
| Paced rhythm, n (%) | 238 (1.9) | 58 (2.2) | 42 (1.6) | withheld |
| VF/VT, n (%) | 582 (4.6) | 141 (5.2) | 146 (5.4) | withheld |
| Chronic total occlusion, n (%) | 663 (5.3) | 140 (5.2) | 154 (5.7) | withheld |
| ECG to angiography, h, median (IQR) | 26.6 (7.4 to 65.4) | 27.5 (7.1 to 67.8) | 26.9 (7.3 to 64.1) | 27.9 (8.2 to 66.5) |

## Table 2

Learning curve of the linear probe on the internal test set

| Fraction | ECGs (OMI) | AUROC, mean (SD) | Seed 42 (95% CI) | AUPRC, mean |
|---|---|---|---|---|
| 1% | 124 (8) | 0.812 (0.030) | 0.785 (0.753–0.814) | 0.255 |
| 2% | 253 (17) | 0.845 (0.012) | 0.835 (0.805–0.862) | 0.294 |
| 5% | 633 (41) | 0.861 (0.006) | 0.856 (0.829–0.880) | 0.338 |
| 10% | 1,253 (80) | 0.868 (0.007) | 0.864 (0.838–0.890) | 0.368 |
| 25% | 3,121 (201) | 0.875 (0.004) | 0.873 (0.845–0.901) | 0.403 |
| 50% | 6,261 (402) | 0.878 (0.003) | 0.875 (0.845–0.903) | 0.414 |
| 100% | 12,556 (801) | 0.884 (0.001) | 0.884 (0.856–0.909) | 0.429 |

## Table 3

Linear probe, scratch network and LP-FT

| Fraction | Probe | Scratch | LP-FT | Probe minus scratch | p | LP-FT minus probe | p |
|---|---|---|---|---|---|---|---|
| 5% | 0.857 | 0.741 | 0.859 | 0.117 (0.092 to 0.141) | <0.001 | 0.0014 (−0.0001 to 0.0028) | 0.120 |
| 10% | 0.867 | 0.775 | 0.870 | 0.093 (0.071 to 0.114) | <0.001 | 0.0026 (0.0005 to 0.0048) | 0.051 |
| 25% | 0.876 | 0.822 | 0.880 | 0.054 (0.036 to 0.072) | <0.001 | 0.0037 (0.0009 to 0.0068) | 0.040 |
| 50% | 0.877 | 0.844 | 0.882 | 0.033 (0.014 to 0.051) | <0.001 | 0.0055 (0.0023 to 0.0091) | 0.010 |
| 100% | 0.884 | 0.856 | 0.887 | 0.028 (0.010 to 0.048) | 0.004 | 0.0036 (−0.0011 to 0.0087) | 0.137 |

## Table 4

STEMI-OMI, NSTEMI-OMI and the discharge STEMI diagnosis on the internal test set

|  | All OMI | STEMI-OMI | NSTEMI-OMI | Specificity |
|---|---|---|---|---|
| AUROC (95% CI) | 0.884 (0.856–0.909) | 0.928 (0.904–0.948) | 0.792 (0.728–0.850) |  |
| Probe, screening threshold: sensitivity | 93.5% | 97.6% | 85.0% | 55.6% |
| Discharge STEMI diagnosis: sensitivity | 67.6% | 100% | 0% | 95.5% |
| Probe at the STEMI diagnosis' specificity: sensitivity | 47.6% | 59.2% | 23.3% | 95.6% |
| STEMI diagnosis or probe: sensitivity | 75.1% | 100% | 23.3% | 93.1% |

## Table 5, published reference values

Values published by the dataset authors (the platform scores are not produced here)

|  | Sensitivity (95% CI) | Specificity | PPV | F1 score |
|---|---|---|---|---|
| ECG expert 1 | 27.7% | 97.2% | 40.7% | 0.330 |
| ECG expert 2 | 42.9% | 94.1% | 33.8% | 0.378 |
| Baseline network | 69.7% | 87.3% | 27.7% | 0.396 |

## Table S2

Configuration search on the validation set

| Model | Learning rate | Batch normalization off | Batch normalization on |
|---|---|---|---|
| Scratch | 3 × 10⁻³ | 0.775 | 0.849 |
| Scratch | 10⁻³ | 0.841 | **0.855** |
| Scratch | 3 × 10⁻⁴ | 0.824 | 0.804 |
| Scratch | 10⁻⁴ | 0.799 | 0.794 |
| LP-FT | 10⁻⁴ | 0.8739 |  |
| LP-FT | 3 × 10⁻⁵ | **0.8744** |  |
| LP-FT | 10⁻⁵ | 0.8727 |  |

## Table S3

Training subsets

| Fraction | ECGs | Patients | OMI | Prevalence | OMI, range over seeds |
|---|---|---|---|---|---|
| 1% | 124 | 119 | 8 | 0.065 | 8–9 |
| 2% | 253 | 238 | 17 | 0.067 | 16–17 |
| 5% | 633 | 596 | 41 | 0.065 | 40–41 |
| 10% | 1,253 | 1,191 | 80 | 0.064 | 79–82 |
| 25% | 3,121 | 2,978 | 201 | 0.064 | 198–204 |
| 50% | 6,261 | 5,956 | 402 | 0.064 | 399–404 |
| 100% | 12,556 | 11,911 | 801 | 0.064 | 801 |
| Validation | 2,696 | 2,552 | 165 | 0.061 |  |
| Internal test | 2,706 | 2,553 | 185 | 0.068 |  |

## Table S4

Paired patient-level bootstrap comparison of test AUROC between learning-curve points

| Comparison | Seed mean: difference (95% CI) | Holm p | Seed 42: difference (95% CI) | Holm p |
|---|---|---|---|---|
| 1% vs. 100% | −0.0727 (−0.0902 to −0.0529) | <0.001 | −0.0987 (−0.1218 to −0.0750) | <0.001 |
| 2% vs. 100% | −0.0396 (−0.0538 to −0.0236) | <0.001 | −0.0483 (−0.0660 to −0.0299) | <0.001 |
| 5% vs. 100% | −0.0236 (−0.0365 to −0.0102) | 0.007 | −0.0278 (−0.0441 to −0.0121) | 0.014 |
| 10% vs. 100% | −0.0164 (−0.0267 to −0.0057) | 0.018 | −0.0191 (−0.0344 to −0.0041) | 0.102 |
| 25% vs. 100% | −0.0090 (−0.0156 to −0.0022) | 0.033 | −0.0106 (−0.0210 to −0.0001) | 0.180 |
| 50% vs. 100% | −0.0063 (−0.0105 to −0.0021) | 0.018 | −0.0085 (−0.0173 to −0.0005) | 0.180 |
| 1% vs. 2% | −0.0331 (−0.0392 to −0.0267) | <0.001 | −0.0504 (−0.0637 to −0.0380) | <0.001 |
| 2% vs. 5% | −0.0160 (−0.0202 to −0.0116) | <0.001 | −0.0205 (−0.0317 to −0.0090) | 0.008 |
| 5% vs. 10% | −0.0072 (−0.0124 to −0.0020) | 0.018 | −0.0087 (−0.0166 to −0.0013) | 0.102 |
| 10% vs. 25% | −0.0075 (−0.0130 to −0.0017) | 0.033 | −0.0085 (−0.0208 to 0.0043) | 0.360 |
| 25% vs. 50% | −0.0026 (−0.0063 to 0.0015) | 0.185 | −0.0021 (−0.0109 to 0.0077) | 0.644 |

## Table S5

Operating characteristics on the internal test set

| Fraction | Sensitivity, screening threshold | Specificity, screening threshold | PPV | NPV | Missed OMI (of 185) | Flagged | Specificity, oracle | Sens. / spec. at 0.5 |
|---|---|---|---|---|---|---|---|---|
| 1% | 0.942 (0.016) | 0.434 (0.087) | 0.111 | 0.990 | 10.7 | 59.1% | 0.408 | 0.458 / 0.894 |
| 2% | 0.944 (0.021) | 0.481 (0.060) | 0.119 | 0.992 | 10.3 | 54.8% | 0.465 | 0.629 / 0.861 |
| 5% | 0.944 (0.014) | 0.506 (0.041) | 0.124 | 0.992 | 10.4 | 52.5% | 0.492 | 0.693 / 0.846 |
| 10% | 0.933 (0.017) | 0.526 (0.044) | 0.127 | 0.991 | 12.4 | 50.5% | 0.457 | 0.735 / 0.845 |
| 25% | 0.932 (0.007) | 0.539 (0.026) | 0.130 | 0.991 | 12.5 | 49.3% | 0.454 | 0.763 / 0.838 |
| 50% | 0.923 (0.013) | 0.568 (0.031) | 0.136 | 0.990 | 14.2 | 46.5% | 0.462 | 0.774 / 0.830 |
| 100% | 0.926 (0.005) | 0.590 (0.023) | 0.143 | 0.991 | 13.6 | 44.5% | 0.501 | 0.770 / 0.835 |

## Table S6

Calibration on the internal test set

| Fraction | Brier, raw scores | Brier, after Platt scaling | Brier, prevalence only | Calibration intercept | Calibration slope | ECE |
|---|---|---|---|---|---|---|
| 1% | 0.110 | 0.059 | 0.064 | −0.04 | 0.92 | 0.015 |
| 2% | 0.103 | 0.055 | 0.064 | 0.11 | 0.99 | 0.010 |
| 5% | 0.118 | 0.054 | 0.064 | 0.04 | 0.98 | 0.008 |
| 10% | 0.111 | 0.053 | 0.064 | 0.05 | 0.99 | 0.010 |
| 25% | 0.097 | 0.050 | 0.064 | 0.13 | 1.05 | 0.008 |
| 50% | 0.110 | 0.049 | 0.064 | 0.06 | 1.01 | 0.009 |
| 100% | 0.118 | 0.049 | 0.064 | 0.08 | 1.01 | 0.008 |

## Table S7

Subgroups and the discharge STEMI diagnosis by training fraction

| Fraction | AUROC, STEMI-OMI | AUROC, NSTEMI-OMI | Screening threshold: sens. STEMI-OMI / NSTEMI-OMI / spec. | At the STEMI diagnosis' specificity: sens. all / NSTEMI-OMI | STEMI diagnosis or probe: sens. / spec. |
|---|---|---|---|---|---|
| 1% | 0.819 (0.785–0.848) | 0.713 (0.649–0.772) | 0.976 / 0.900 / 0.388 | 0.205 / 0.100 | 0.708 / 0.925 |
| 2% | 0.887 (0.860–0.911) | 0.728 (0.664–0.787) | 0.984 / 0.883 / 0.385 | 0.319 / 0.100 | 0.708 / 0.931 |
| 5% | 0.896 (0.869–0.920) | 0.772 (0.719–0.823) | 0.968 / 0.917 / 0.455 | 0.378 / 0.150 | 0.724 / 0.925 |
| 10% | 0.910 (0.885–0.933) | 0.769 (0.714–0.823) | 0.968 / 0.883 / 0.500 | 0.384 / 0.117 | 0.714 / 0.929 |
| 25% | 0.921 (0.895–0.943) | 0.773 (0.712–0.831) | 0.968 / 0.867 / 0.508 | 0.432 / 0.217 | 0.746 / 0.930 |
| 50% | 0.922 (0.895–0.944) | 0.778 (0.706–0.840) | 0.968 / 0.867 / 0.542 | 0.449 / 0.183 | 0.735 / 0.931 |
| 100% | 0.928 (0.904–0.948) | 0.792 (0.728–0.850) | 0.976 / 0.850 / 0.556 | 0.476 / 0.233 | 0.751 / 0.931 |

## Table S8

PTB-XL and the confounder controls

| Setting | Training ECGs (positive) | Test ECGs (prevalence) | AUROC | AUPRC |
|---|---|---|---|---|
| Chongqing, full training set (reference) | 12,556 (801) | 2,706 (6.8%) | 0.884 (mean of 10 seeds) | 0.429 |
| PTB-XL, full training set | 17,418 (4,379) | 2,198 (25.0%) | 0.930 (mean of 10 seeds; seed 42: 0.930, 95% CI 0.917–0.941) | 0.842 |
| PTB-XL, test prevalence matched | 17,418 (4,379) | 1,769 (6.8%) | 0.930 (median of 500 draws; 95% range 0.911–0.949) | 0.639 (0.577–0.700) |
| PTB-XL, training positives matched | 3,186 (801) | 2,198 (25.0%) | 0.919 (mean of 10 seeds; range 0.913–0.923) | 0.823 |

## Table S9

OMI cases confined to one culprit territory

| Culprit territory | OMI ECGs | AUROC (95% CI) | Sensitivity, screening threshold (95% CI) | Discharge diagnosis of STEMI (95% CI) |
|---|---|---|---|---|
| LAD | 60 | 0.892 (0.849–0.930) | 93.3% (84.1–97.4) | 75.0% (62.8–84.2) |
| LCX | 37 | 0.836 (0.763–0.900) | 86.5% (72.0–94.1) | 59.5% (43.5–73.7) |
| RCA | 54 | 0.917 (0.884–0.946) | 98.1% (90.2–99.7) | 70.4% (57.2–80.9) |

## Table S10

Subgroup and sensitivity analyses

| Group | ECGs | OMI | AUROC (95% CI), 100% of the data | AUROC (95% CI), 5% of the data |
|---|---|---|---|---|
| All test ECGs | 2,706 | 185 | 0.884 (0.856–0.909) | 0.856 (0.829–0.880) |
| **Sex** |  |  |  |  |
| Female | 1,114 | 46 | 0.899 (0.853–0.939) | 0.881 (0.829–0.924) |
| Male | 1,592 | 139 | 0.868 (0.832–0.900) | 0.833 (0.799–0.864) |
| **Age** |  |  |  |  |
| Below 65 years | 1,223 | 85 | 0.900 (0.866–0.931) | 0.880 (0.844–0.911) |
| 65 years or older | 1,483 | 100 | 0.869 (0.828–0.907) | 0.834 (0.795–0.872) |
| **ECG to angiography** |  |  |  |  |
| Up to 6 h | 579 | 75 | 0.871 (0.829–0.907) | 0.847 (0.806–0.886) |
| 6 to 24 h | 591 | 44 | 0.856 (0.792–0.913) | 0.832 (0.778–0.882) |
| 24 to 72 h | 1,014 | 48 | 0.909 (0.872–0.943) | 0.862 (0.810–0.910) |
| More than 72 h | 522 | 18 | 0.850 (0.727–0.948) | 0.846 (0.742–0.932) |
| **Sensitivity analysis** |  |  |  |  |
| One ECG per patient, closest to angiography | 2,553 | 176 | 0.886 (0.861–0.909) | 0.860 (0.834–0.884) |
| Paced rhythm and VF/VT excluded | 2,527 | 174 | 0.890 (0.862–0.915) | 0.864 (0.837–0.888) |
| Prior PCI excluded | 2,495 | 175 | 0.889 (0.865–0.912) | 0.858 (0.831–0.882) |
| ECG within 24 h of angiography | 1,170 | 119 | 0.868 (0.835–0.899) | 0.845 (0.812–0.876) |
| **OMI subtype** |  |  |  |  |
| STEMI-OMI | 2,646 | 125 | 0.928 (0.904–0.948) | 0.896 (0.869–0.920) |
| NSTEMI-OMI | 2,581 | 60 | 0.792 (0.728–0.850) | 0.772 (0.719–0.823) |
| **Culprit territory** |  |  |  |  |
| LAD | 2,581 | 60 | 0.892 (0.849–0.930) | 0.881 (0.831–0.924) |
| LCX | 2,558 | 37 | 0.836 (0.763–0.900) | 0.811 (0.754–0.862) |
| RCA | 2,575 | 54 | 0.917 (0.884–0.946) | 0.857 (0.811–0.898) |

## Table S11

OMI cases detected and missed at the screening threshold

|  | Detected | Missed |
|---|---|---|
| OMI ECGs, n | 173 | 12 |
| STEMI-OMI, n (%) | 122 (71) | 3 (25) |
| NSTEMI-OMI, n (%) | 51 (29) | 9 (75) |
| Age, years, mean (SD) | 64.9 (12.9) | 65.5 (11.4) |
| Female, n (%) | 42 (24) | 4 (33) |
| ECG to angiography, h, median (IQR) | 8.5 (4.0 to 31.3) | 17.5 (9.0 to 34.9) |
| Culprit LAD, n (%) | 56 (32) | 4 (33) |
| Culprit LCX, n (%) | 32 (18) | 5 (42) |
| Culprit RCA, n (%) | 53 (31) | 1 (8) |
| Culprit Left main, n (%) | 2 (1) | 0 (0) |
| Culprit Multiple territories, n (%) | 18 (10) | 1 (8) |
| Culprit None recorded, n (%) | 12 (7) | 1 (8) |
