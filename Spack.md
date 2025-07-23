# Spack configuration for devel and prod

_Updated 07/21/2025 for v1.0_

## Overview

The typical Spack installation keeps everything in one place under the $spack location, typically where the Spack git repo was cloned.  With version 1.0 a substantial amount of code is also stored in ~/.spack when an
environment is created.  **Note: ~/.spack from a previous release is not compatible with v1.0, ~/.spack must be removed before creating an environment in Spack v1.0.**
Working within the main Spack path is prone to error and possibly overwriting packages currently in use.
A better approach is to set up prod and devel environments where devel can install packages into a view and, after testing, publish those packages to a "build cache" for consumption by other environments such as prod or even by users in their own local Spack install.
The prod environment would be tasked with creating modules for users based on the cached binaries.
Both building in devel and refreshing modules in prod could be automated with CI/CD (Jenkins for example).
Note: This document will not cover installing packages as "Docker" images to an OCI repo.

## Installation

Installation of Spack is done using the typical git clone and then creating environments.  **Note: The ~/.spack directory should be deleted if upgrading to v1.0 from a previous version.**

```shell
git clone --branch=releases/v1.0 https://github.com/spack/spack.git
source spack/share/spack/setup-env.sh
spack env create devel
spack env create prod
```

The spack.yaml configuration files need to be modified once the environments are created.  See below for specifics.  In the configuration files $spack refers to the root directory of Spack, this is
/software/spack/spack on Coeus and Orca clusters.
The root directory can also be set using the SPACK_ROOT environment variable.

**Note:** The devel and prod configurations described below could be created on
separate servers in order to fully protect the production installation accessed
by users with modules.  This assumes a shared space for the build cache.  In an
ideal world the build cache would be copied to an artifact repository such as Nexus.

## Development (devel) configuration and use

Activate the environment that was created above.
```shell
spack env activate devel
```

Then replace spack.yaml with this configuration.  Note the different configuration for view, giving a path and a projection containing the hash.  This projection avoids errors from duplicate packages.  Duplicate packages can creep into the environment due to specific versions in the spack.yaml specs.  Avoid specific versions unless needed for some external application.
```yaml
# This is a Spack Environment file.
#
# It describes a set of packages to be installed, along with
# configuration settings.
spack:
  # add package specs to the `specs` list
  compilers:
  - compiler:
      spec: gcc@=13.2.0
      paths:
        cc: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gcc
        cxx: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/g++
        f77: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gfortran
        fc: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gfortran
      flags: {}
      operating_system: rocky9
      target: x86_64
      modules: []
      environment: {}
      extra_rpaths: []
  - compiler:
      spec: gcc@=12.2.0
      paths:
        cc: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gcc
        cxx: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/g++
        f77: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gfortran
        fc: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gfortran
      flags: {}
      operating_system: rocky9
      target: x86_64
      modules: []
      environment: {}
      extra_rpaths: []
  packages:
    all:
      target: [x86_64_v4]
    gcc:
      buildable: false
      externals:
      - spec: gcc@13.2.0 languages='c,c++,fortran'
        prefix: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl
        extra_attributes:
          compilers:
            c: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gcc
            cxx: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/g++
            fortran: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gfortran
      - spec: gcc@12.2.0 languages='c,c++,fortran'
        prefix: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx
        extra_attributes:
          compilers:
            c: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gcc
            cxx: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/g++
            fortran: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gfortran
    slurm:
      externals:
      - spec: slurm@23.11.10
        prefix: /usr
      buildable: false
    libglx:
      require: [opengl]
    opengl:
      buildable: false
      externals:
      - prefix: /usr
        spec: opengl@4.6
        #hwloc:
        #  buildable: false
        #  externals:
        #  - spec: hwloc@2.10.0
        #    prefix: /software/builds/hwloc/2.10.0
        #pmix:
        #  buildable: false
        #  externals:
        #  - spec: pmix@5.0.3
        #    prefix: /software/builds/pmix/5.0.3
        #ucx:
        #  buildable: false
        #  externals:
        #  - spec: ucx@1.16.0
        #    prefix: /software/builds/ucx/1.16.0
  # Software specs go here
  specs:
  - gcc@13.2.0
  - gcc@12.2.0
  - cmake@3.27.9
  - openmpi@4.1.4 cuda=true fabrics=ucx schedulers=slurm
  - openmpi@5.0.3 cuda=true fabrics=ucx schedulers=slurm
  - cuda@11.8.0
  - cuda@12.4.0
  - julia@1.10.2
  - go@1.24.4
  - openblas@0.3.26
  - mpich@4.2.1 cuda=true slurm=true
  - apptainer@1.1.9 suid=false
  - python@3.13.5
  - hpl@2.3 ^openblas threads=openmp
  - php
  - blas
  - hpcg@3.1
  - py-notebook@6.5.4
  - r@4.5.1
  - wps
  - wrf
  view:
    devel:
      root: /software/spack/views/devel
      projections:
        all: "{name}-{version}-{compiler.name}-{compiler.version}-{hash}"
  concretizer:
    unify: when_possible
  # LMOD module configuration, however we want this in the prod environment
  # modules:
  #   default:
  #     enable:
  #     - lmod
  #     roots:
  #       lmod: /scratch/spack/modules
  #     lmod:
  #       hierarchy: []
  #       core_compilers:
  #       - gcc@13.2.0
  #       - gcc@12.2.0
  #       hide_implicits: true
  #       hash_length: 0
  #       projections:
  #         all: '{name}/{version}-{compiler.name}-{compiler.version}'
  #         gcc: '{name}/{version}'
  #       cuda:
  #         environment:
  #           prepend_path:
  #             LD_LIBRARY_PATH: '{prefix}/lib64'
  #       gcc:
  #         environment:
  #           prepend_path:
  #             LD_LIBRARY_PATH: '{prefix}/lib64'
  #       openmpi:
  #         environment:
  #           set:
  #             PMIX_MCA_psec: ^munge
```
Things to note, there is a different path for modules than the default given in modules.yaml, and the default compiler is the Rocky Linux provided gcc@11.5.0.  There is an override in the view for icu4c due to name conflicts that were encountered.
## Build Cache
### GPG

GPG keys need to be created before building a binary cache.
```
spack gpg init
spack gpg create spack help-rc@pdx.edu
```
### Paths

Chose a globally accessible location in NFS for the build cache directory,
such as /software/spack/cache.  An artifact repository will also work well, 
such as Sonatype Nexus.

Then create/update the cache.
```shell
spack env deactivate
spack env activate devel
spack buildcache push --with-build-dependencies /software/spack/cache
```
or, after creating a repository on Nexus
```shell
spack buildcache push --with-build-dependencies http://localhost:8081/repository/spack/
```

## System Config

Make sure
  libstdc++-static-11.5.0-5.el9_5.x86_64
is installed (it is not installed normally).

## Production (prod) configuration and use

The configuration file (spack.yaml) needs to look like this.  Note, the mirror configuration for where the devel environment has built the cache and the view.
```yaml
# This is a Spack Environment file.
#
# It describes a set of packages to be installed, along with
# configuration settings.
spack:
  # add package specs to the `specs` list
  specs:
  - cmake
  - openmpi@4.1.4 cuda=true fabrics=ucx schedulers=slurm
  - openmpi@5.0.3 cuda=true fabrics=ucx schedulers=slurm
  - cuda@11.8.0
  - cuda@12.4.0
  - julia@1.10.2
  - go@1.24.4
  - openblas
  - mpich@4.2.1 cuda=true slurm=true
  - apptainer@1.1.9 suid=false
  - python@3.13.5
  - hpl@2.3 ^openblas threads=openmp
  - php
  - blas
  - hpcg@3.1
  - py-notebook@6.5.4
  - r@4.5.1
  - wps
  - wrf
  - nco
  view:
    prod:
      root: /scratch/spack/views/prod
      projections:
        all: "{name}-{version}-{compiler.name}-{compiler.version}-{hash}"
  concretizer:
    unify: when_possible
  mirrors:
    cache: /scratch/spack/cache
  modules:
    default:
      enable:
      - lmod
      roots:
        lmod: /scratch/spack/modules
      lmod:
        hierarchy: []
        core_compilers:
        - gcc@13.2.0
        hide_implicits: true
        hash_length: 0
        projections:
          all: '{name}/{version}-{compiler.name}-{compiler.version}'
          gcc: '{name}/{version}'
          ncl: '{name}/{version}'
        cuda:
          environment:
            prepend_path:
              LD_LIBRARY_PATH: '{prefix}/lib64'
        gcc:
          environment:
            prepend_path:
              LD_LIBRARY_PATH: '{prefix}/lib64'
        netcdf-c:
          environment:
            prepend_path:
              LD_LIBRARY_PATH: '{prefix}/lib64'
        netcdf-fortran:
          environment:
            prepend_path:
              LD_LIBRARY_PATH: '{prefix}/lib'
        netcdf-cxx4:
          environment:
            prepend_path:
              LD_LIBRARY_PATH: '{prefix}/lib64'
        openmpi:
          environment:
            set:
              OMPI_MCA_btl: self,vader
              PSM2_MULTI_EP: '0'
  packages:
    all:
      target: [x86_64_v4]
    gcc:
      buildable: false
      externals:
      - spec: gcc@13.2.0 languages='c,c++,fortran'
        prefix: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl
        extra_attributes:
          compilers:
            c: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gcc
            cxx: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/g++
            fortran: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-13.2.0-efzpr6sylxbini7rcdtagoqaka7pjwtl/bin/gfortran
      - spec: gcc@12.2.0 languages='c,c++,fortran'
        prefix: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx
        extra_attributes:
          compilers:
            c: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gcc
            cxx: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/g++
            fortran: /software/spack/spack_compilers/opt/spack/linux-rocky9-x86_64_v4/gcc-11.5.0/gcc-12.2.0-lpmiwnoeiudhpld6slptc37md6afktnx/bin/gfortran
    slurm:
      externals:
      - spec: slurm@23.11.10
        prefix: /usr
      buildable: false
    libglx:
      require: [opengl]
    opengl:
      buildable: false
      externals:
      - prefix: /usr
        spec: opengl@4.6
```

Packages can be added with 'spack add package' and then 'spack install package' to create the environment view.

Modules (discussed elsewhere in the KB) are created with the 'spack module lmod refresh' command.

## Miscellaneous
### Upstream versus Mirror

A mirror provides pre-built binary packages that speed up installation significantly.  On the other hand an upstream configuration is a reference to another Spack install and the cached sources there.  The latter would be used to avoid downloading from Internet sources.
Uninstall a package

At times it may necessary to uninstall a package such as when there is a newer version, or when a package is no longer needed.  If a package is to be removed it should be removed from all environments and from the build cache.
```shell
spack env activate devel
spack uninstall --remove package
spack env deactivate
spack env activate prod
spack uninstall --remove package
spack module lmod refresh --delete-tree
spack mirror list
# remove the package from the listed mirror path
```
### Perl Modules

Some systems such as [GBS-SNP-CROP](https://github.com/halelab/GBS-SNP-CROP)
require several specialized Perl modules, such as 
``` Perl
use Parallel::Forkmanager;
```
These Perl modules are installed separately with Spack as in
``` script
spack add perl-parallel-forkmanager perl-list-moreutils perl-moo
spack install
```
The resulting modules need to be added the module file as dependencies.
``` lua
depends_on("perl-list-moreutils")
depends_on("perl-parallel-forkmanager")
depends_on("perl-moo")
```
This is one example, there may be many other systems that may require other Perl modules.

## References

[Spack documentation](https://spack.readthedocs.io/en/latest/)

[Spack Tutorial (with slide deck)](https://spack-tutorial.readthedocs.io/en/latest/)

[Installation Tutorial](https://spack-tutorial.readthedocs.io/en/latest/tutorial_basics.html)

[Environments Tutorial](https://spack-tutorial.readthedocs.io/en/latest/tutorial_environments.html)

[Configuration Tutorial](https://spack-tutorial.readthedocs.io/en/latest/tutorial_configuration.html)

[Binary Caches Tutorial](https://spack-tutorial.readthedocs.io/en/latest/tutorial_binary_cache.html)

