# 1 Interaction Test

When an allele or residual was associated (p < 0.05) with the disease, tests for independence, difference in association, combined action, interaction and linkage disequilibrium (LD) are used to determine the strongest association.

Table 1 Number of individuals with/without (+/-) factor A and/or factor B.

|Factor A|Factor B |Number of Cases|Number of Controls|
|--------|---------|---------------|------------------|
|+       |+        |x1             |y1                |
|+       |-        |x2             |y2                |
|-       |+        |x3             |y3                |
|-       |-        |x4             |y4                |

Table 2 Summary of the ten tests (2x2 Tables)

|Comparison                      |a       |b      |c     |d     |Test [Number]              |
|--------------------------------|--------|-------|------|------|---------------------------|
|A vs. non-A                     |x1+x2   |x3+x4  |y1+y2 |y3+y4 |[1] A associated?          |
|B vs. non-B                     |x1+x3   |x2+x4  |y1+y3 |y2+y4 |[2] B associated?          |
|++ vs. -+                       |x1      |x3     |y1    |y3    |[3] A associated in B-positives? |
|+- vs. --                       |x2      |x4     |y2    |y4    |[4] A associated in B-negatives? |
|++ vs. +-                       |x1      |x2     |y1    |y2    |[5] B associated in A-positives? |
|-+ vs. --                       |x3      |x4     |y3    |y4    |[6] B associated in A-negatives? |
|+- vs. -+                |x2      |x3     |y2    |y3  |[7] Difference between A and B association?|
|++ vs. --                       |x1      |x4     |y1    |y4    |[8] Combined A-B association?     |
|Association A and B in Cases    |x1      |x2     |x3    |x4    |[9] Linkage disequilibrium in cases|
|Association A and B in Controls |y1      |y2     |y3    |y4    |[10] Linkage disequilibrium in controls|

```
Both test 3 and test 4 are significant: A is associated with the disease independently of B.
Both test 5 and test 6 are significant: B is associated with the disease independently of A.
Both test 3 and test 5 are significant: A and B show interaction.
Test 7 is significant: Difference between A and B is associated with the disease.
Test 8 is significant: A and B have combined action.
Test 9 is significant: A and B are in LD in cases.
Test 10 is significant: A and B are in LD in controls.
```

# 2 Options

```
--file input0.txt　     [Mandatory]
--interaction           [Mandatory]
--test                  [Default]
--level                 [Default]
--out output.txt        [Default]
--print                 [Optimal]
--consensus             [Optimal, for residual level only]
--digit                 [Default, for allele level only]
--freq                  [Default, for allele level only]    
```

## 2.1 Level to test (--level)

Two levels `--level residue` and `--level allele` for amino acid and allele test, respectively. Default is `--level residue`.

## 2.2 Test to be used (--test)

Only `--test fisher` and `--test chisq` can be used here. Default is `--test fisher`.

## 2.3 Digits resolution (--digit)

Test of association using two digits, four digits or six digits. When two was used, alleles such as `A*02:01` and `A*02:06` will be combined as `A*02`. Default value is 4.

## 2.4 Minimal allele/allele group frequency (--freq)

A value between 0 and 1. Only alleles/allele groups have frequency higher than this threshold will be included in association analysis. Default value is 0. 

## 2.5 Output file name (--out)

Default value is `output.txt`.

## 2.6 Print output to screen (--print)

Specify `--print` will print all results to screen (still write results to the output file).

## 2.7 Consensus sequence (--consensus)

When low resolution HLA typing was used in the input file, the program takes the consensus string of all possible high-resolution HLA typings, marking polymorphic amino acid positions as unknown.

# 3 Examples


