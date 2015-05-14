# Amino Acid Association

If there are more than one amino acid in a position, a test will be performed for each amino acid to test whether it is distributed differently between cases and controls.

# Options

```
--infile input0.txt　   [Mandatory]
--assocAA               [Mandatory]
--test                  [Default]
--out output.txt        [Default]
--print                 [Optimal]
--consensus             [Optimal]
```

Currently, only `--test fisher` and `--test chisq` are available for amino acid association analysis. See [here](https://github.com/felixfan/PyHLA/wiki/Amino-Acid-Alignment#option---consensus) about option `--consensus`.

# Example of the Output

```
python PyHLA.py --infile input0.txt --assocAA --consensus
```

By default, Fisher's exact test was used. Each `ID` contains three parts: gene, position and residue. `A_case` and  `B_case` are the number of cases carry and do not carry the residue at this position, respectively. `A_ctrl` and `B_ctrl` are the number of controls carry and do not carry the residue at this position, respectively. `P` denotes the p value of the test. `OR` is the odds ratio calculated with Haldane's correction of Woolf's method.
```
ID                    A_case  B_case  A_ctrl  B_ctrl         P      OR
A_3_H                   1158       0     842       0   1.00000    1.38
A_3_Q                      7    1151       2     840   0.31789    2.19
A_9_F                    566     592     399     443   0.52589    1.06
A_9_S                    403     755     291     551   0.92425    1.01
A_9_T                    364     794     251     591   0.46171    1.08
A_9_Y                    752     406     560     282   0.47487    0.93
...

DQB1_116_I                 1    1157       7     835   0.01171    0.14
DQB1_116_V                91    1067      73     769   0.51052    0.90
DQB1_125_A                91    1067      73     769   0.51052    0.90
DQB1_125_S                 1    1157       7     835   0.01171    0.14
DQB1_126_H                 1    1157       7     835   0.01171    0.14
DQB1_126_Q                91    1067      73     769   0.51052    0.90
DQB1_133_Q                 1    1157       7     835   0.01171    0.14
DQB1_133_R                91    1067      73     769   0.51052    0.90
DQB1_135_D                 6    1152      13     829   0.03269    0.35
DQB1_135_G                89    1069      69     773   0.67565    0.93
...
```