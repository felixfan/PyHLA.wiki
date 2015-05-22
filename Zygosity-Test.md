# Zygosity Test

When an allele or residual was associated (p < 0.05) with the disease, three tests are performed here to identify whether a homozygote or heterozygote condition differentiates susceptibility to the disease.


|case        |hom     | absent    |
|------------|--------|-----------|
|**control** |**hom** | **absent**|

|case        |het     | absent    |
|------------|--------|-----------|
|**control** |**het** | **absent**|

|case        |hom     | het    |
|------------|--------|--------|
|**control** |**hom** | **het**|

# 1 Options

```
--file input0.txt　     [Mandatory]
--zygosity              [Mandatory]
--test                  [Default]
--level                 [Default]
--out output.txt        [Default]
--print                 [Optimal]
--consensus             [Optimal, for residual level only]
--digit                 [Default, for allele level only]
--freq                  [Default, for allele level only]               
```

## 1.1 Level to test (--level)

Two levels `--level residue` and `--level allele` for amino acid and allele test, respectively. Default is `--level residue`.

## 1.2 Test to be used (--test)

Only `--test fisher` and `--test chisq` can be used here. Default is `--test fisher`.

## 1.3 Digits resolution (--digit)

Test of association using two digits, four digits or six digits. When two was used, alleles such as `A*02:01` and `A*02:06` will be combined as `A*02`. Default value is 4.

## 1.4 Minimal allele/allele group frequency (--freq)

A value between 0 and 1. Only alleles/allele groups have frequency higher than this threshold will be included in association analysis. Default value is 0. 

## 1.5 Output file name (--out)

Default value is `output.txt`.

## 1.6 Print output to screen (--print)

Specify `--print` will print all results to screen (still write results to the output file).

## 1.7 Consensus sequence (--consensus)

When low resolution HLA typing was used in the input file, the program takes the consensus string of all possible high-resolution HLA typings, marking polymorphic amino acid positions as unknown.


