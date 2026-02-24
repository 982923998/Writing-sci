# Results Writing Guide

> Load `paper-context.md` for actual findings to report.
> Results = data presentation only. No interpretation here (that belongs in Discussion).

## Structure

### 3.1 Participant Characteristics
- State group matching: age, sex, IQ not significantly different (give statistics)
- Report motion QC: mean FD per group, n excluded
- "Table 1 summarizes the demographic and clinical characteristics of all participants."

### 3.2 [Primary Finding]
- State the result, refer to figure/table, give statistics
- Template: "Compared to HC, individuals with ASD exhibited significantly [increased/reduced] [measure] in the [region/network] ([statistic], p=[value], Cohen's d=[value]; Figure 1)."

### 3.3 [Secondary Findings — Brain-Behavior Correlations]
- Template: "[Brain measure] in [region] was positively correlated with ADOS total scores in the ASD group (r=[value], p=[value]), indicating that more severe symptoms were associated with greater [measure] (Figure 2)."

### 3.4 [Exploratory / Whole-brain Analyses] (if applicable)
- Report with FDR-corrected threshold; include MNI coordinates and cluster size

## Statistical Reporting Standards

| Measure | What to Report |
|---|---|
| Group comparison | t(df)=X.XX, p=X.XXX, Cohen's d=X.XX, 95% CI [X, X] |
| Correlation | r=X.XX, p=X.XXX (partial r if covariates used) |
| Whole-brain cluster | Region name (atlas), MNI peak (x,y,z), cluster size (voxels), t=X.XX, p=X.XXX (FDR-corrected) |
| Classification accuracy | Accuracy=XX.X%, AUC=X.XX, sensitivity=XX%, specificity=XX% |

## Figure and Table Rules

- Every figure and table must be referenced in text: "As shown in Figure 1..." or "(Figure 1)"
- Never duplicate data in both a table and a figure
- Figure legends must be self-explanatory (define abbreviations, state statistical threshold)
- Table 1: always demographics; Table 2: main results or connectivity matrix

## Checklist

- [ ] Past tense throughout
- [ ] No interpretation statements ("this suggests..." → move to Discussion)
- [ ] All results reference a figure or table
- [ ] Exact p-values reported (not "p<0.05")
- [ ] Effect sizes reported for all comparisons
- [ ] Multiple comparisons correction method mentioned
- [ ] Motion results (mean FD, exclusions) reported in 3.1
- [ ] Negative/null results reported, not silently omitted

---

## Writing Template

```
### 3.1 Participant Characteristics
The ASD and HC groups were well-matched on age (t([df]) = [X], p = [X]),
sex (χ²(1) = [X], p = [X]), and full-scale IQ (t([df]) = [X], p = [X]).
Mean framewise displacement did not differ significantly between groups
(ASD: [X±X] mm; HC: [X±X] mm; p = [X]). Table 1 presents full demographic details.

### 3.2 [Primary Finding]
Compared to HC, individuals with ASD exhibited significantly [increased/reduced]
[measure] in the [region/network] (t([df]) = [X], p = [X], Cohen's d = [X]; Figure 1).
[Additional clusters if whole-brain: Table 2 lists all significant clusters with MNI
peak coordinates and cluster sizes.]

### 3.3 Brain-Behavior Correlations
[Measure] in the [region] was [positively/negatively] correlated with [ADOS/SRS]
scores in the ASD group (r = [X], p = [X]; Figure 2), indicating that [direction of
relationship].

### 3.4 [Secondary / Exploratory Analyses] (if applicable)
[Report additional analyses with appropriate correction.]
```
