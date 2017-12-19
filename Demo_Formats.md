# Demography File Formats
## Dadi SFS Files
Dadi expects the joint SFS to be coded in a specific way for reading from files.
The format, written with guidance from the manual, is as follows:

```
# Comment
# Another comment
N1 ... NP folded/unfolded
0...0 0...1 0...2 0...P 0...1,0 0...1,1 0...1,2 0...1,P ...
mask(0...0) mask(0...1) mask(0...2) mask(0...P) mask(0...1,0) ...
```

`N1 ... NP` are integers that give the dimensionality of the array. It is a
vector of numbers where each number is 1+ the number of samples from each
population (because there are `0 to n` frequency site classes). This line ends
with either `folded` or `unfolded`.  `P` is the number of populations sampled.
The joint SFS is given all on one line, with the indexing scheme presented. The
mask is a binary vector that says whether a particular cell in the array should
be excluded from the analysis or not, with `0` meaning a cell is included, and
`1` meaning a cell is removed. Generally, the first and last elements are masked
(fixation of A1 and A2 in all pops, respectively).
