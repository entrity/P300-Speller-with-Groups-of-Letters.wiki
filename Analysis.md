## Character analysis

```
ui   cchar dchar  csel  (correct char, discounted correct char, correct selection)
---- ----- -----  ----
nwui 9.000 7.000  (27)
nwui 8.667 3.333  (26)
nwui 8.667 4.667  (26)
nwui 9.000 4.333  (27)
nwui 9.667 7.667  (29)
base     6    -2  (6)
base     3   -11  (3)
base     4    -8  (4)
base     4    -8  (4)
base     5    -5  (5)
```

## Basic

_on old and new ui using EEG only_

- 5 trials each
- 4 segments per trial
- 10 (or 30) trials each

### New UI
```
eeg
score 0.706250
[True, True, True, True, False, True, True, True, True, True, False, True, True, True, True, True, True, True, False, True, True, True, True, True, True, True, True, True, True, True]
sum: 27 / 30   (0.900000)
eeg
score 0.760417
[True, False, True, True, True, True, True, True, False, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, False, True, True, True, True, False]
sum: 26 / 30   (0.866667)
eeg
score 0.731250
[True, True, True, True, True, True, True, True, True, False, True, True, False, True, True, True, True, False, True, True, True, True, True, True, True, True, True, True, False, True]
sum: 26 / 30   (0.866667)
eeg
score 0.764583
[True, True, True, True, True, False, True, True, False, False, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True]
sum: 27 / 30   (0.900000)
eeg
score 0.768750
[True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, True, False, True, True, True, True, True, True]
sum: 29 / 30   (0.966667)
```
### Original UI
```
base
score 0.875000
[True, True, False, True, True, False, False, True, True, False]
sum: 6 / 10   (0.600000)
base
score 0.860417
[True, False, False, True, False, False, True, False, False, False]
sum: 3 / 10   (0.300000)
base
score 0.858333
[True, True, False, True, False, False, False, False, False, True]
sum: 4 / 10   (0.400000)
base
score 0.856250
[False, True, True, False, True, False, False, False, False, True]
sum: 4 / 10   (0.400000)
base
score 0.879167
[True, True, False, True, True, False, False, False, True, False]
sum: 5 / 10   (0.500000)
```