# Allele Association Analysis

Methods for association analysis between HLA alleles and diseases.

# 1 Options

```
--infile input0.txt　   [Mandatory]
--assoc                 [Mandatory]
--digit 4               [Default]
--test fisher           [Default]
--model allelic         [Default]
--freq 0                [Default]
--adjust FDR            [Default]
--out output.txt        [Default]
--print                 [Optimal]
--perm N                [Optimal]
--seed S                [Optimal]
--exclude EXCLUDE.txt   [Optimal]
--covar COVAR.txt       [Optimal, for logistic and linear regression only]
--covarname COVARNAME   [Optimal, for logistic and linear regression only]
```

## 1.1 Digits resolution (--digit)

Test of association using two digits, four digits or six digits. When two was used, alleles such as A*02:01 and A*02:06 will be combined as A*02. Default value is 4.

## 1.2 Methods for association test (--test)

```
chisq       Pearson chi-squared test (For disease traits, 2 x 2 coningency table)
fisher      Fisher's exact test (For disease traits, 2 x 2 coningency table)
logistic    logistic regression (For disease traits)
linear      linear regression (For quantitative traits)
raw         Pearson chi-squared test (For disease traits, 2 x m coningency table) 
score       Score test proposed by Galta (2005) et al. (For disease traits)
delta       Population frequency difference between cases and controls 
            (For disease traits,Fisher's exact test)
```

When linear or logistic regression was used, assume A*01:01 is the test allele, then A*01:01 A*01:01 is code as 2, A*01:01 A*01:02 is code as 1, and A*01:02 A*01:03 is code as 0.

Default value is fisher.

## 1.3 Genetic model to test (--model)

When Pearson chi-squared test or Fisher's exact test was used, three genetic models can be specified.

```
allelic    compares one allele against the others group together
dom        compares individuals carry one allele against individuals do not carry it
rec        compares individuals carry homozygous of one allele against other individuals
```

Default value is allelic.

**Note:** --model only effect when --test chisq or --test fisher is specified.

## 1.4 Minimal allele/allele group frequency (--freq)

A value between 0 and 1. Only alleles/allele groups have frequency higher than this threshold will be included in association analysis. Default value is 0. When `--perm` is specified, it is better to set a higher value than 0 to `--freq` to reduce permutation time.

