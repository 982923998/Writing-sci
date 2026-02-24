# Methods Writing Guide

> Load `paper-context.md` for your specific parameters (scanner, pipeline, software versions).

## Required Subsections (in order)

### 2.1 Participants
- Ethics approval + IRB number (required first sentence)
- Recruitment source and dates
- ASD diagnostic criteria: DSM-5 + ADOS-2 and/or ADI-R
- Inclusion/exclusion criteria
- Refer to Table 1 for demographics

### 2.2 MRI Data Acquisition
- Scanner brand, model, field strength — from paper-context: 扫描仪信息
- Sequence parameters: TR, TE, flip angle, voxel size, number of volumes — from paper-context: 序列参数

### 2.3 Image Preprocessing
- Software name + version + citation — from paper-context: 软件/流程
- List preprocessing steps in order
- Head motion exclusion criteria (mean FD threshold) — from paper-context: 头动阈值

### 2.4 [Analysis]
- Atlas or ROI definition — from paper-context: 分析方法
- Feature computation method

### 2.5 Statistical Analysis
- Group comparison method + covariates (age, sex, IQ, mean FD)
- Multiple comparisons correction method
- Software + version — from paper-context: 统计软件

## Checklist

- [ ] Past tense throughout
- [ ] Ethics statement in first paragraph
- [ ] Scanner manufacturer + field strength stated
- [ ] Preprocessing software + version cited
- [ ] Head motion exclusion criteria defined
- [ ] All abbreviations defined at first use
- [ ] Covariates listed
- [ ] Multiple comparisons correction method stated
- [ ] Statistical software and version cited

## Common Pitfalls

- Describing results in Methods section
- Missing reagent/software version numbers
- Not stating the motion exclusion threshold
- Using "patients" instead of "participants" or "individuals with ASD"

---

## Writing Template

```
### 2.1 Participants
This study was approved by the Institutional Review Board of [Institution] (No. [XXX]).
[n ASD] individuals with ASD and [n HC] typically developing controls were recruited.
ASD diagnosis was established according to DSM-5 criteria [ref] and confirmed by
[ADOS-2 / ADI-R]. Inclusion criteria: (1) age [XX–XX] years; (2) full-scale IQ ≥ [70];
(3) [other criteria]. Exclusion criteria: (1) neurological disorders or head trauma;
(2) MRI contraindications; (3) excessive head motion (mean FD > [0.5] mm).
Demographic and clinical characteristics are summarized in Table 1.

### 2.2 MRI Data Acquisition
MRI data were acquired on a [field strength] Tesla [brand model] scanner using a
[n]-channel head coil.
[Structural T1w]: TR = [X] ms, TE = [X] ms, TI = [X] ms, flip angle = [X]°,
voxel size = [X×X×X] mm³, [n] slices.
[rs-fMRI]: TR = [X] ms, TE = [X] ms, flip angle = [X]°, voxel size = [X×X×X] mm³,
[n] volumes, duration = [X] min. Participants were instructed to remain still with eyes
[open/closed/fixated on a crosshair].

### 2.3 Image Preprocessing
[Modality] data were preprocessed using [software, version] [citation]. Steps included:
[step 1], [step 2], [step 3]. Participants were excluded if mean framewise displacement
(FD) exceeded [0.5] mm or if more than [20]% of volumes were identified as motion
outliers (FD > [0.5] mm).

### 2.4 [Analysis Name]
[Describe atlas/ROI definition, feature extraction method.]

### 2.5 Statistical Analysis
Group differences were examined using [method], with [age, sex, IQ, mean FD] as
covariates. Brain-behavior correlations were computed using [method] in the ASD group
only. Statistical significance was set at p < 0.05, [FDR/FWE]-corrected. All analyses
were performed using [software, version].
```
