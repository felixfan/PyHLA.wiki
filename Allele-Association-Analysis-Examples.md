# 1. Output of Allele Association Analysis

Output contains several fields depend on which commands were used.

```
Allele        Allele name
Gene          Gene name
A_case        Count of this allele in cases
B_case        Count of other alleles in cases
A_ctrl        Count of this allele in controls
B_ctrl        Count of other allele in controls
F_case        Frequency of this allele in cases
F_ctrl        Frequency of this allele in controls
Freq          Frequency of this allele in cases and controls
Chisq         Chi-square
DF            Degree of freedom
P_Chisq       P-value for Pearson's chi-squared test
P_FET         P-value for Fisher's exact test
P_Logit       P-value for logistic regression
P_raw         P-value for raw test
P_Linear      P-value for linear regression
U             Score test U
Delta         Population frequency difference
OR            Odds ratio
beta          Regression coefficient
L95           Lower bound of 95% confidence interval for odds ratio or regression coefficient
U95           Upper bound of 95% confidence interval for odds ratio or regression coefficient
P_adj         Multiple testing adjusted p value 
P_perm        P-value for permutation test
PermN         Number of permutation with statistic larger than the original data
PermNA        Number of permutation with NA statistic
```

# 2. Disease trait (Case/Control Study)

## 2.1 Fisher's exact test and Pearson's chi-squared test

Fisher's exact test is the default option.
```
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --perm 10000
```

Pearson's chi-squared test
```
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test chisq
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test chisq --perm 10000
```

For each allele, a 2 X 2 coningency table contains the count of this allele and the count of the other alleles in the same gene in cases and controls was created. The total number of test is the number of alleles have frequency in cases or controls higher the the threshold specified by option `--freq`.

The output includes: `Allele`, `A_case`, `B_case`, `A_ctrl`, `B_ctrl`, `F_case`, `F_ctrl`, `Freq`, `OR`, `L95`, `U95`, `P_adj`. The output of Pearson's chi-squared test also includes: `Chisq`, `DF`, `P_Chisq`. The output of Fisher's exact test also includes: `P_FET`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.


## 2.2 Logistic Regression

```
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test logistic
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test logistic --perm 10000
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test logistic --covar covar.txt --covarname age,bmi
```

For each allele, one individual will be coded as 2, 1, 0, if the individual has two copies, one copy, and zero copy of this allele, respectively. The total number of test is the number of alleles have frequency in cases or controls higher the the threshold specified by option `--freq`.

The output includes: `Allele`, `A_case`, `B_case`, `A_ctrl`, `B_ctrl`, `F_case`, `F_ctrl`, `Freq`, `L95`, `U95`, `P_adj`, `OR`, and `P_Logit`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.

## 2.3 Raw Test

```
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test raw
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test raw --perm 10000
```

Raw test performs a Pearson's chi-squared test on the `2 x m` contingency tables for each gene. `m` is the number of alleles have frequency in cases or controls higher the the threshold specified by option `--freq`.

The output includes: `Gene`, `Chisq`, `DF`, `P_raw`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.

Alleles for each gene were used to create the `2 x m` contingency tables were also listed.

## 2.4 Score U Test

```
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test score
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test score --perm 10000
```

Score test calculated the score test U using the formula proposed by Galta et al. (2005). The output includes: `Gene`, and `U`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.

Alleles for each gene were used to calculate `U` were also listed.

## 2.5 Delta Test

```
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test delta
python PyHLA.py --file input0.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test delta --perm 10000
```

Population frequency difference between cases and controls. Similar with `--test fisher --model dom`. The difference is that `--test fisher --model dom` only use alleles that are common in both cases and controls, but `--test delta` use all alleles (alleles only in cases or only in controls were also included). Another difference is that the odds ratio of `--test delta` is calculated with Haldane's correction of Woolf's method.

The output includes: `Allele`, `Delta`, `P_FET`, `OR` and `P_adj`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.

# 3 Quantitative trait
## 3.1 Linear Regression

```
python PyHLA.py --file input1.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test linear
python PyHLA.py --file input1.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test linear --perm 10000
python PyHLA.py --file input1.txt --assoc --digit 4 --freq 0.05 --adjust FDR --test linear --covar covar.txt --covarname age,bmi
```

For each allele, one individual will be coded as 2, 1, 0, if the individual has two copies, one copy, and zero copy of this allele, respectively. The total number of test is the number of alleles have frequency  higher the the threshold specified by option `--freq`.

The output includes: `Allele`, `Freq`, `L95`, `U95`, `P_adj`, `beta`, and `P_Linear`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.

[Home](https://github.com/felixfan/PyHLA/wiki) [Previous](https://github.com/felixfan/PyHLA/wiki/Data-Summary)  [Next](https://github.com/felixfan/PyHLA/wiki/Allele-Association-Analysis-Examples)
