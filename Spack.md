# Spack configuration for prod

_Updated 07/21/2025 for v1.0_

## Overview

The typical Spack installation keeps everything in one place under the $spack location, typically where the Spack git repo was cloned.  With version 1.0 a substantial amount of code is also stored in ~/.spack when an
environment is created.  Part of the installation procedure below is relocating the repo definitions out of ~/.spack and into $spack/repo.

Note: This document will not cover installing packages as "Docker" images to an OCI repo.

## Installation

Installation of Spack is done using the typical git clone and then creating environments. The ~/.spack directory must be deleted, and configuration change done to prevent environments from conflicting repo specifications.  

All work in Spack needs to be done as the spack user.
``` shell
sudo su - spack
cd
rm -rf .spack
```

Get the current version of Spack, and the local config files.
``` shell
cd /software/spack
git clone --branch releases/v1.1 https://github.com/spack/spack.git v1.1
git clone git@github.com:orca-accelerator/orca-config.git
```
Set up the environment.
``` shell
source /software/spack/v1.1/share/spack/setup-env.sh
# set the repo directory so ~/.spack is not used
mkdir /software/spack/v1.1/repos
spack repo set --destination /software/spack/v1.1/repos --scope defaults builtin
spack env create prod
spack env activate prod
mkdir /software/spack/v1.1/view
mkdir /software/spack/v1.1/modules
cd /software/spack/v1.1/var/spack/environments/prod/
cp /software/spack/orca-config/spack/v1.1/prod/var/spack/environments/prod/spack.yaml .
# These two command lines are for reference,
# the spack.yaml file should already have these changes.
#spack compiler add /software/spack/gcc/opt/spack/linux-zen4/gcc-13.4.0-oxbf4xf36avhl3rjfqmklxylfiqv6gwq/bin/gcc
#spack compiler rm gcc@11.5.0
spack concretize
spack install
spack module lmod refresh
```
Test the modules if desired.
``` shell
module purge
module unuse /software/spack/modules/linux-rocky9-x86_64/Core
module use /software/spack/v1.1/modules/linux-rocky9-x86_64/Core
module use /software/spack/v1.1/modules/linux-rocky9-x86_64/gcc/13.4.0
```
## Adding a new repo for development packages
We will be using llama-cpp in this example.

Create a new repo directory in /software/spack/v1.1/repos.
``` shell
mkdir /software/spack/v1.1/repos/repos/spack_repo/local
```
Add the following to repo.yaml in that directory.
``` yaml
repo:
  namespace: local
  api: v2.2
```
Add the repo to Spack.
``` shell
spack repo add /software/spack/v1.1/repos/repos/spack_repo/local
```
Make a directory called packages in that new repo path.
```
mkdir /software/spack/v1.1/repos/repos/spack_repo/local/packages
```
Copy any package files needed to that directory. Package descriptions 
are in files called package.py in a directory that is the name of the package.
Read the 
[Spack package tutorial ](https://spack-tutorial.readthedocs.io/en/latest/tutorial_packaging.html)
for more info.

Using llama-cpp as our example we need to first get the develop branch of the spack package repo, then copy the packages to our local repo.
```
git clone --branch=develop https://github.com/spack/spack-packages
cd spack-packages
cp -r repos/spack_repo/builtin/packages/llama_cpp /software/spack/v1.1/repos/repos/spack_repo/local/packages
# llama-cpp depends on ggml package which is not in the production 
# package repo but still needs to be in the default builtin.
cp -r repos/spack_repo/builtin/packages/ggml /software/spack/v1.1/repos/repos/spack_repo/builtin/packages
```

<!-- 
## Future
Working within the main Spack path is prone to error and possibly overwriting packages currently in use.
A better approach is to set up prod and devel environments where devel can install packages into a view and, after testing, publish those packages to a "build cache" for consumption by other environments such as prod or even by users in their own local Spack install.
The prod environment would be tasked with creating modules for users based on the cached binaries.
Both building in devel and refreshing modules in prod could be automated with CI/CD (Jenkins for example).

We will start with the devel environment as a separate installation.  Using separate installations of Spack insures separation between devel and prod, and provides for hosting the environments on different nodes.  Additionaly, this allows for testing Spack updates in devel without affecting prod.

```shell
sudo su - spack
cd /software/spack
git clone --branch=releases/v1.0 https://github.com/spack/spack.git devel
source devel/share/spack/setup-env.sh
spack env create devel
# we still need a Spack "environment" to provide views and buildcache.
```

The spack.yaml configuration files need to be modified once the environment is created.  See below for specifics.  In the configuration files $spack refers to the root directory of Spack, this is
/software/spack/spack on Coeus and Orca clusters.
The root directory can also be set using the SPACK_ROOT environment variable.

**Note:** The devel and prod configurations described below could be created on
separate servers in order to fully protect the production installation accessed
by users with modules.  This assumes a shared space for the build cache.  In an
ideal world the build cache would be copied to an artifact repository such as Nexus.

## Development (devel) configuration and use

Activate the environment that was created above, and change the repo file destination.
```shell
spack env activate devel
mkdir /software/spack/devel/repos
spack repo set --destination /software/spack/devel/repos --scope defaults builtin
```

Then replace spack.yaml with this configuration.  Note the different configuration for view, giving a path and a projection containing the hash.  This projection avoids errors from duplicate packages.  Duplicate packages can creep into the environment due to specific versions in the spack.yaml specs.  Avoid specific versions unless needed for some external application.

[devel spack.yaml](https://raw.githubusercontent.com/orca-accelerator/orca-config/refs/heads/spack_v1.0/spack/devel/var/spack/environments/devel/spack.yaml)

Things to note, there is a different path for modules than the default given in modules.yaml, and the default compiler is the Rocky Linux provided gcc@11.5.0.  There is an override in the view for icu4c due to name conflicts that were encountered.
## Packages
Binary packages will be built for predefined Spack repos using the spec list in the spack.yaml file.
```shell
sudo su - spack
cd /software/spack
source devel/share/spack/setup-env.sh
spack env activate devel
spack concretize
spack install
``` -->
<!-- 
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
source /software/spack/v1.0/share/spack/setup-env.sh
spack env activate prod
spack buildcache push --signed --with-build-dependencies file:///software/spack/cache
```
If there has been a Nexus repo created for this,
```shell
# example
spack buildcache push --with-build-dependencies http://localhost:8081/repository/spack/
```
## Using a build cache in a personal project

Clone Spack as before, but clone into a project space.
``` shell
git clone --branch releases/v1.0 https://github.com/spack/spack.git
source spack/share/spack/setup-env.sh
spack env create project
spack env activate project
spack mirror add cache file:///software/spack/cache # or wherever it was created
spack add spec(s)
spack concretize
spack buildcache install -fou
# Where spec[s] are one or more package specifications, such as r@4.5.1
```
-->
## System Config

Make sure
  libstdc++-static-11.5.0-5.el9_5.x86_64
is installed (it is not installed normally).
<!-- 
## Production (prod) configuration and use

The configuration file (spack.yaml) needs to look like this.  Note, the mirror configuration for where the devel environment has built the cache and the view.

[prod spack.yaml](https://raw.githubusercontent.com/orca-accelerator/orca-config/refs/heads/spack_v1.0/spack/prod/var/spack/environments/prod/spack.yaml)

Activate the environment.
```shell
cd /software/spack
source prod/share/spack/setup-env.sh
mkdir prod/repos
# this must be done before creating an environment
spack repo set --destination /software/spack/prod/repos --scope defaults builtin
spack env create prod
spack env activate prod
```
Make sure the mirror cache is up to date for any changes devel has made.
```shell
spack buildcache update-index mirror
```
Packages can be added with 'spack add package' and then 'spack install package' to create the environment view.

Modules (discussed elsewhere in the KB) are created with the 'spack module lmod refresh' command. 
-->

## Miscellaneous
### Upstream versus Mirror

A mirror provides pre-built binary packages that speed up installation significantly.  On the other hand an upstream configuration is a reference to another Spack install and the cached sources there.  The latter would be used to avoid downloading from Internet sources.

### Uninstall a package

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

