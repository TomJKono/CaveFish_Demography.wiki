# Demography Dadi Package
For this project, I decided that a reasonable approach to run the demographic
analyses is with a Python package. Note that this is different from the actual
`dadi` software package, and is specific to the cave fish work.

## A Note on `scipy`
The `scipy.optimize.anneal` function for simulated annealing was deprecated in
`scipy` version `0.14`. The latest version of `scipy` at the time of writing is
`0.19`, which does not have the `scipy.optimize.anneal` method.  You can verify
it with the following:

```
python
Python 2.7.8 (default, Aug 29 2014, 11:54:09)
[GCC 4.4.7 20120313 (Red Hat 4.4.7-4)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import scipy
sc>>> scipy.__version__
'0.14.0'
```

If you do not have the correct versions of the packages, the package will print
an error message and quit.

## Package Structure
The package is the `Demography/Scripts/cavefish_dadi` directory in the
repository. That directory must remain intact (the file and folder structure
cannot change) for it to function. You do not have to run any of the Python
scripts within the `cavefish_dadi` direcrtory; all work with the package is done
through the `SEM_CaveFish_Dadi.py` script. The `SEM_CaveFish_Dadi.py` script
must stay with the `cavefish_dadi` for it to work.

### Modules in the Package
The package consists of three modules: `Models`, `Optim`, and `Support`. The
`Models` module contains the demographic models that we would like to run. The
`Optim` module contains functions for finding optima of the surfaces for a given
demographic model. The `Support` module contains functions for making the
package run smoothly - parsing arguments and providing user-friendly error
messages, for instance.

Like other Python modules, they can be accessed with `import` statements.

## Running Analyses
All analyses are run through the
`Demography/Scripts/cavefish_dadi/SEM_CaveFish_Dadi.py` script. The script is
written to take arguments like a typical UNIX-style command line tool.

### Basic Invocation and Help Message
If you run the script without arguments, or with the `-h` flag, you will get
the following message:

```
usage: SEM_CaveFish_Dadi.py [-h] -f SFS -m {SI,SC,AM,IM,SC2M,AM2M,IM2M} -p POP
                            [-o OUT] [-n NITER] [-r REPLICATES] -l LENGTH

Cave fish dadi analyses

optional arguments:
  -h, --help            show this help message and exit
  -f SFS, --sfs SFS     Joint SFS file, in dadi format
  -m {SI,SC,AM,IM,SC2M,AM2M,IM2M}, --model {SI,SC,AM,IM,SC2M,AM2M,IM2M}
                        Specify a model to run. May be specified multiple
                        times, with different models.
  -p POP, --pop POP     Population labels. Must be specified in order that
                        they are listed in dadi SFS file.
  -o OUT, --out OUT     Output prefix for results files. Defaults to
                        CaveFish_Dadi_Out
  -n NITER, --niter NITER
                        Number of iterations for the simulated annealing.
  -r REPLICATES, --replicates REPLICATES
                        Number of replicates to perform for each model.
  -l LENGTH, --length LENGTH
                        Length of the locus. Note that this is the size of
                        region, including invariant sites, that was used to
                        generate the SFS.
```

### Command Line Arguments
This table summarizes the arguments to the script:

| Flag | Description | Default | Required | Notes |
|------|-------------|---------|----------|-------|
| `-f` | Input joint SFS file | None | Yes | NA |
| `-m` | Model to run | None | Yes | Can be specified multiple times to run multiple models. Only certain values are allowed. See examples. |
| `-p` | Population labels | None | Yes | Must be specificed twice to give two labels. | 
| `-o` | Output file prefix for the text report and the plot | `CaveFish_Dadi_Out` | No | NA |
| `-n` | Maximum number of simulated annealing iterations | 10 | No | NA |
| `-r` | Number of independent replicates of optimum-searching | 1 | No | NA |
| `-l` | Locus length for theta calculations | None | Yes | This is **not** the number of sites - it is the length of DNA sequenced to discover varaiants used in the joint SFS |

### Example Usage
#### Example 1: Choy-Rascon With SI Model
In this run, we will specify the SI model, with a maximum of 500 annealing
iterations, 20 independent replicates, and a locus length of 11426 bp.

```bash
python SEM_CaveFish_Dadi.py \
    -f choy_rascon_2d_wlfanc.sfs \
    -p Choy \
    -p Rascon \
    -n 500 \
    -r 20 \
    -l 114426 \
    -m SI
```

This will create two output files:

```
Choy_Rascon_CaveFish_Dadi_Out_SI.txt
Choy_Rascon_CaveFish_Dadi_Out_SI_Comp.pdf
```

The `.txt` file has the text report (explained below), and the `.pdf` file has
the plots that compare the model to the data.

#### Example 2: Choy-Rascon With Seven Models
In this run, we will specify all seven models, with the same parameters as
above.

```bash
python SEM_CaveFish_Dadi.py \
    -f choy_rascon_2d_wlfanc.sfs \
    -p Choy \
    -p Rascon \
    -n 500 \
    -r 20 \
    -l 114426 \
    -m SI -m SC -m AM -m IM -m SC2M -m IM2M -m AM2M
```

This will create a pair of `.txt` and `.pdf` files for each model.

#### Example 3: Running Seven Models in Parallel
You can specify the seven models in a bash `for` loop, then run them with GNU
`parallel`:

```
for m in SI SC AM IM SC2M IM2M AM2M
do
    echo "python SEM_CaveFish_Dadi.py -f choy_rascon_2d_wlfanc.sfs -p Choy -p Rascon -n 500 -r 20 -l 114426 -m ${m}"
done | parallel
```

## Output Format
Each successful run of the dadi package will generate a text report and a
PDF figure. The text report contains de-scaled parameter value estimates and
optimum values found from each replicate of simulated appealing. The PDF figure
will contain a four-panel plot of the data, model, and residuals of fitting the
model to the data.

### Text Report
The text report is wrtten to be R-friendly. The header lines (prefixed with `#`)
contain de-scaled estimates of parameter estimates. The data rows contain the
names of the parameters, and their scaled estimates. You can check for
convergence by comparing the optimum values across replicates.

An example of the text report is shown below:

```
#Pop 1: Choy
#Pop 2: Rascon
#Model: SI
#Max iterations: 5
#Data Likelihood: -3255.95927766
#Optimized Likelihood: -1550.37886737
#AIC: 3108.75773475
#4*Na*u*L: 972.539311263
#Na: 708273.841655
#N1: 718411.331417
#N2: 369722.960777
#Ts: 263048.337442
Iteration   N1  N2  Ts
Initial 1   1   1
Perturbed_0 0.606944558338  1.79049379003   0.562314045703
Perturbed_1 0.840209618639  1.79967138617   1.66308570697
Hot_Anneal_0    1.27065901658   0.550862206834  0.216695509589
Hot_Anneal_1    0.914560847306  0.417676403484  0.154319941967
Cold_Anneal_0   0.961746517816  0.52698636746   0.188097419277
Cold_Anneal_1   1.08232833895   0.491049865625  0.179681846605
BFGS_0  1.00109346023   0.514695843688  0.187399998879
BFGS_1  1.02753244451   0.529315494958  0.183993552558
Hot_Mean    1.09260993194   0.484269305159  0.185507725778
Cold_Mean   1.02203742838   0.509018116543  0.183889632941
BFGS_Mean   1.01431295237   0.522005669323  0.185696775718
```

### PDF Figure
An example of the PDF figure is shown below (note that this is a very short
dummy run, and not real results):

![Example PDF figure](Choy_Rascon_Choy-Rascon_SI_Comp.png)

## Extending the Package
I've chosen the Python package structure because it should be relatively easy to
maintain and extend. New pieces can be plugged into the existing structure
without disrupting other pieces.

### Adding New Models
To add a new model, write it into a Python script, and save it into the
`Demography/Scripts/cavefish_dadi/Models/` directory. Next, add an entry for it
into the `MODELS` list defined in 
`Demography/Scripts/cavefish_dadi/Support/arguments.py`. Then, you can access it
via `import` statements in the control script. It will be easier to illustrate
with an example.

#### Example: Adding the `IM2M` model to the package.
