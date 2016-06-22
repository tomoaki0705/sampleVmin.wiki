## behavior of vmin and vpmin
### vmin 
- code
```c
int16x8_t min0 = vminq_s16(a, b);
```
- result
```
a   :   1       2       4       8       16      32      64      128
b   :   10      10      10      10      10      10      10      10
min0:   1       2       4       8       10      10      10      10
```
- compares each element from two vectors and get the smaller one

### vpmin
- code
```c
int16x4_t min1 = vpmin_s16(vget_low_s16(min0), vget_high_s16(min0));
```
- result
```
min0:   1       2       4       8       10      10      10      10
min1:   1       4       10      10
```
- compares adjacent elements and return the smaller one
- element `(i*2)` and `(i*2)+1` will be compared
- vpminq is part of ARMv8 (aarch64)