In this document, we list the visible modules available on Orca. There are also hidden modules that correspond to implicit dependencies of the visible modules.

We also give a brief reason for providing a visible module.

Most modules on Orca are provided by Spack, but some are custom.

## Spack Modules

- Compiling C, C++, Fortran applications
  - cmake
  - r@4.5.1
  - gcc@13.4.0
- Linear algebra
  - blas
  - openblas
- Python
  - python@3.12.9
  - python@3.13.5
- LaTeX
  - texlive
- MPI
  - openmpi@5.0.8+cuda fabrics=ucx schedulers=slurm
  - mpich@4.3.0+cuda+slurm
- CUDA
  - cuda@11.8.0
  - cuda@12.9.0
- Containers
  - apptainer@1.4.1~suid

## Non-Spack Modules