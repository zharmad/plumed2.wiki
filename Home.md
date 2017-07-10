# Readme and installation notes
If there are questions, please contact me at pchen@embl.de - I usually check emails twice on weekdays. I do not currently have a unit-testing suite built to test all changes, so some of the constraints may not be working as intended as I last checked them. 

## Introduction and Download
This is a forked distribution of PLUMED v2.X from Bussi lab.
The branch containing the quaternion orientations is called "orient-q", currently forked off the master branch in Aug 2016 pertaining to PLUMED v2.3.

After cloning, checkout orient-q. There will be two files:
- src/colvar/Quaternion.cpp (containing the COLVAR)
- src/tools/Vector.h (containing the 4D vector manipulation primitives)

## Installation
The quaternion module should not require additional programs aside from PLUMED's own requirements. But as an example, here is one of my configuration flags using MPI, GSL and an external LAPACK.

`./configure --prefix=/local/pchen/programs/plumed-dev --enable-shared --enable-mpi --enable-gsl --enable-debug --enable-external-lapack CXXFLAGS="-O3"`

This was installed on Centos 6.x, 7.x, and an Ubuntu.

## Usage
The colvar QUATERNION contains the elements w,x,y,z individually. This is tracked with respect to a reference file by computing an RMSD fit, copied from the RMSD colvar. Documentation also available within Quaternion.cpp

QUATERNION takes a number of ARGUMENTS:
- REFERENCE : Reference file. The occupancy column determines if the atom is used to calculate fitting and orientation.
- REFERENCE_B : Second reference file similar to above. If also given, compute the relative orientation between two selections, where the unit Quaternion is defined as the relative orientation of the two reference PDBs.
- NORM_DIRECTION : A quaternion by which values are normalized due to the fact that q = -q. This is by default (1,0,0,0).

Example plumed files are shown below:
### Reporting Quaternions:
`WHOLEMOLECULES ENTITY0=1-90`

`q: QUATERNION REFERENCE=./reference.pdb NORM_DIRECTION=w`

`PRINT STRIDE=1 ARG=q.w,q.x,q.y,q.z FILE=colvar-q FMT=%16g`

### Constraining Quaternions:
- NB: This does not preserve quaternion norm as it is a harmonic on each individual element: a hardcoded limitation of the way it's currently implemented. Advise against serious interpretation of energies.

`WHOLEMOLECULES ENTITY0=1-1231`

`q: QUATERNION REFERENCE=./reference.pdb NORM_DIRECTION=w`

`RESTRAINT ARG=q.w AT=1 KAPPA=20 LABEL=rest0`

`PRINT STRIDE=250 ARG=q.w,q.x,q.y,q.z,rest0.bias FILE=colvar-0`

`WHOLEMOLECULES ENTITY0=1-1231`

`q: QUATERNION REFERENCE=./reference.pdb NORM_DIRECTION=0.5,0.5,0.5,0.5`

`RESTRAINT ARG=q.w,q.x,q.y,q.z AT=0.5,0.5,0.5,0.5 KAPPA=20,20,20,20 LABEL=rest`

`PRINT STRIDE=250 ARG=q.w,q.x,q.y,q.z,rest.bias FILE=colvar-xyz`

- Constraining two domains to a particular relative orientation:

`WHOLEMOLECULES ENTITY0=1-2689`

`q: QUATERNION REFERENCE=./ref-plumed-D.pdb REFERENCE_B=./ref-plumed-P.pdb NORM_DIRECTION=0.1130,0.8924,0.0860,-0.4282`

`RESTRAINT ARG=q.w,q.x,q.y,q.z AT=0.1130,0.8924,0.0860,-0.4282 KAPPA=24.94,24.94,24.94,24.94 LABEL=rest0`

`PRINT STRIDE=250 ARG=q.w,q.x,q.y,q.z,rest0.bias FILE=colvar-0`

# Citation
I suggest to cite the latest PLUMED-2 paper, and the JPCB paper in 2017: http://pubs.acs.org/doi/abs/10.1021/acs.jpcb.6b11703
