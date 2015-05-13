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
P_chisq       P-value for Pearson's chi-squared test
P_FET         P-value for Fisher's exact test
P_logistic    P-value for logistic regression
P_linear      P-value for linear regression
U             Score test U
OR            Odds ratio
beta          Regression coefficient
L95           Lower bound of 95% confidence interval for odds ratio or regression coefficient
U95           Upper bound of 95% confidence interval for odds ratio or regression coefficient
P_adj         Multiple testing adjusted p value 
P_perm        P-value for permutation test
PermN
PermNA
```

# 2. Disease trait (Case/Control Study)

## 2.1 Fisher's exact test and Pearson's chi-squared test

Fisher's exact test is the default option.
```
python PyHLA.py --infile input0.txt --assoc --digit 4 --freq 0.05
python PyHLA.py --infile input0.txt --assoc --digit 4 --freq 0.05 --perm 10000
```

Pearson's chi-squared test
```
python PyHLA.py --infile input0.txt --assoc --digit 4 --freq 0.05 --test chisq
python PyHLA.py --infile input0.txt --assoc --digit 4 --freq 0.05 --test chisq --perm 10000
```

For each allele, a 2 X 2 coningency table contains the count of this allele and the count of the other alleles in the same gene in cases and controls was created. The total number of test is the number of alleles have frequency in cases or controls higher the the threshold specified by option `--freq`.

The output includes: `Allele`, `A_case`, `B_case`, `A_ctrl`, `B_ctrl`, `F_case`, `F_ctrl`, `Freq`, `OR`, `L95`, `U95`, `P_adj`. The output of Pearson's chi-squared test also includes: `Chisq`, `DF`, `P_chisq`. The output of Fisher's exact test also includes: `P_FET`. When `--perm` is used, `P_perm`, `PermN` and  `PermNA` are added to the output.


## 2.2 