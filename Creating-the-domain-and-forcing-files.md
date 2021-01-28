 This page describes the creation of the domain and forcing files used in the SO-WISE gyre configuration. It is a record for transparency and reproducibility. 

# Install mitgcm_python

The mitgcm_python package is a toolkit for constructing model setups in MITgcm. On BAS HPC, I first navigated into a suitable directory on the Expose drive. Next, I cloned a fresh copy of MITgcm and mitgcm_python:

```
git clone https://github.com/mitgcm/mitgcm
git clone https://github.com/knaughten/mitgcm_python
```
Next, since I'm using tsch, I use this command to set a required environment variable:

```
setenv PYTHONPATH (path_to_mitgcm)/MITgcm/utils/python/MITgcmutils
```

Note that this environment variable is only set for a single terminal session. One could add it to a startup script, if desired. At present, mitgcm_python is written in Python 2, so I had to switch modules:

```
module swap python/conda3 python/conda-python-2.7.14
```

Finally, I entered the command `python` and imported the packages:

```
import mitgcm_python
import MITgcmutils
```

There were no error messages, which is a good sign. 

# Establish the grid

## Define lat-lon points
Next, we can define the grid using the 'latlon_points' function as follows. Import some specific utilities:
```
from mitgcm_python.make_domain import *
```
For the SO-WISE (gyre) grid, we will try this initial configuration:
```
lon, lat = latlon_points(-85, 30, -84.2, -30, 0.25, 'delY')
```
Which produces the following:
```
Northern boundary moved to -29.9313968126
Writing delY

Changes to make to input/data:
xgOrigin=275
ygOrigin=-84.2
dxSpacing=0.25
delYfile='delY' (and copy this file into input/)

Nx = 460 which has the factors [1, 2, 4, 5, 10, 20, 23, 46, 92, 115, 230, 460]
Ny = 558 which has the factors [1, 2, 3, 6, 9, 18, 31, 62, 93, 186, 279, 558]
If you are happy with this, proceed with interp_bedmap2. At some point, choose your tile size based on the factors and update code/SIZE.h.
Otherwise, tweak the boundaries and try again.
```
We typically want tiles in the 15-30 range, so we may experiment with the following configurations:
```
Nx = {20, 23}
Ny = {18, 31}
```
Which puts the number of cores between 360 and 713. On ARCHER2, there are 128 cores per node, and 16 cores per NUMA region. We can ask Mike Mineter for expert advice on how to distribute the tiles across the compute nodes. 

## Interpolate BEDMAP2 and GEBCO bathymetry

## Edit land mask

## Choose vertical layer thickness

## Filling, digging, and zapping grid problems

## Write to binary
