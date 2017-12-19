# Demography Software Installation
Software instllation for the demography project. Software is downloaded to
`/home/mcgaughs/shared/Software`, but is installed in a user-specific location.
You must execute the commands in here to install the software for yourself.

## Dadi
Clone the latest version of Dadi, and install it to a user-writable location
in the Python module search path. 

### Dadi on MSI
Use a custom Python environment created by
`conda` to install the software. You need to use the 
`/home/mcgaughs/shared/Software/dadi_env.yml` file to build the environment:

```bash
module load python3/3.4
cd /home/mcgaughs/shared/Software
conda env create -f dadi_env.yml
source activate dadi_env
pip install numpy --upgrade
```

Then you are ready to clone and install Dadi:
```bash
git clone https://bitbucket.org/gutenkunstlab/dadi.git
cd dadi
python setup.py install
```

Verify that you have the program installed:

```bash
cd ~
python
>>> import dadi
```

#### `dadi_env.yml`
The `dadi_env.yml` file is used to install specific dependencies for dadi on
MSI. The contents are pasted below:

```yml
name: dadi_env
dependencies:
    - python=2.7
    - scipy=0.14
    - numpy=1.9
    - matplotlib
```

### Dadi on Local Workstation
Installing dadi on your local workstation will be easier than installing it on
MSI. You just need to install the proper version of scipy:

```bash
pip install "scipy==0.14"
```

Then install dadi as per usual:

```bash
git clone https://bitbucket.org/gutenkunstlab/dadi.git
cd dadi
python setup.py install
```
