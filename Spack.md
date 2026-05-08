# Spack configuration for prod

_Updated 02/11/2026 for v1.1.1_

## Overview

The typical Spack installation keeps everything in one place under
the $spack location, typically where the Spack git repo was cloned. 
After version 1.0 a substantial amount of code is also stored in ~/.spack
when an environment is created.  Part of the installation procedure below
is relocating the repo definitions out of ~/.spack and into $spack/repo.
Another part of this process is installing a current version of gcc in 
an external (to spack) location.  This needs to be done first.
The bootstrap process is as follows:

* [Install gcc](https://github.com/orca-accelerator/orca-config/wiki/Spack#install-gcc). 
* [Install Spack](https://github.com/orca-accelerator/orca-config/wiki/Spack#install-spack) and copy spack.yaml from Git.
* create a [Spack module](https://github.com/orca-accelerator/orca-config/wiki/Spack#Create-a-Spack-module) for user access to build specialized packages.

Note: This document will not cover installing packages as "Docker" images to an OCI repo.

## Using Spack for a personal project

Spack is available as a module, from there all the existing packages are available and any new ones necessary can be installed in your personal space (the module sets this up for you).

Note: This also needs to be documented in the https://orca.pdx.edu web pages.

## System Config

Make sure
  libstdc++-static-11.5.0-5.el9_5.x86_64
is installed (it is not installed normally).

## Install gcc

The main Spack build environment depends on an external GCC compiler, the system
GCC 11.5.0 is available but for stability we will build GCC 13.4.0 and 12.5.0 with
Spack as a separate environments, then refer to it in the main build environment.
``` shell
cd /software/spack
git clone --branch v1.1.1 --single-branch --shallow-since "2026-01-01" https://github.com/spack/spack.git gcc
cd gcc
source share/spack/setup-env.sh
spack repo set --destination /software/spack/gcc/repos --scope defaults builtin
mkdir -p modules
spack env create gcc13
spack env activate gcc13
spack add gcc@13.4.0
spack concretize --force
spack install
spack env deactivate
spack env create gcc12
spack env activate gcc12
spack add gcc@12.5.0
spack concretize --force
spack install
```
Edit the config file (spack config edit), and add the following.
``` yaml
  modules:
    default:
      enable:
      - lmod
      roots:
        lmod: /software/spack/gcc/modules
```
Now create the modules.
``` shell
spack module lmod refresh --delete-tree
```
You should now have a GCC compiler that can be configured into your spack
environment as an external compiler.

## Install Spack

Installation of Spack is done using the typical git clone and then creating
environments. The ~/.spack directory must be deleted first, and configuration
change done to prevent environments from conflicting repo specifications.  

All work in Spack needs to be done as the spack user.
``` shell
sudo su - spack
cd
rm -rf .spack
```
The instructions here will freeze the environment at a specific tag/release in
a detatched head state.
Additionally, creating a local branch with 'git switch' will isolate any changes
to config etc.

Get the current version of Spack, and the local config files.
``` shell
cd /software/spack
git clone --branch v1.1.1 --single-branch --shallow-since "2026-01-01" https://github.com/spack/spack.git v1.1.1
git clone git@github.com:orca-accelerator/orca-config.git
```

Set up the environment and clone the packages repo (automatic with the environment).
``` shell
cd v1.1.1
git switch -c psu/202602 # or whatever is appropriate
source share/spack/setup-env.sh
# set the repo directory so ~/.spack is not used
mkdir /software/spack/v1.1.1/repos
spack repo set --destination /software/spack/v1.1.1/repos --scope defaults builtin
spack env create prod
spack env activate prod
mkdir -p /software/spack/v1.1.1/modules
cd /software/spack/v1.1.1/var/spack/environments/prod/
cp /software/spack/orca-config/spack/v1.1.1/spack.yaml .
spack concretize --force
spack install
spack module lmod refresh --delete-tree
```
## Create a Spack module

A module to load spack is necessary to make it easier for users to
install specialized packages without the help of administrators.
``` shell
mkdir -p /software/modulefiles/spack
cp /software/spack/orca-config/modulefiles/spack/v1.1.1.lua /software/modulefiles/spack
rsync -av /software/spack/orca-config/spack/defaults /software/spack
ln -s /software/spack/v1.1.1/opt/spack /software/spack/upstream
```

## Adding a new repo for development packages
We will be using llama-cpp in this example.

Create a new repo directory in /software/spack/v1.1/repos.
``` shell
mkdir /software/spack/v1.1.1/repos/repos/spack_repo/local
```

Add the following to repo.yaml in that directory.
``` yaml
repo:
  namespace: local
  api: v2.2
```

Make a directory called packages in that new repo path.
```
mkdir /software/spack/v1.1.1/repos/repos/spack_repo/local/packages
```

Add the repo to Spack.
``` shell
spack repo add /software/spack/v1.1.1/repos/repos/spack_repo/local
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
cp -r repos/spack_repo/builtin/packages/llama_cpp /software/spack/v1.1.1/repos/repos/spack_repo/local/packages
cp -r repos/spack_repo/builtin/packages/ollama /software/spack/v1.1.1/repos/repos/spack_repo/local/packages
# llama-cpp depends on ggml package which is not in the production 
# package repo but still needs to be in the default builtin.
cp -r repos/spack_repo/builtin/packages/ggml /software/spack/v1.1.1/repos/repos/spack_repo/builtin/packages
```
Then build the packages.
``` shell
sudo su - spack
source /software/spack/v1.1.1/share/spack/setup-env.sh
spack add llama-cpp~blas
spack add ggml~blas
spack add ollama
spack install ggml~blas
spack install llama-cpp~blas ollama
spack module lmod refresh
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
```
-->

<!--
## Build Cache
### Upstream versus Mirror

A mirror provides pre-built binary packages that speed up installation significantly. 

On the other hand an upstream configuration is a reference to another Spack install
and the cached sources there.  The latter would be used to avoid downloading from
Internet sources.

### GPG

GPG keys need to be created before building a binary cache.
```
spack gpg init
spack gpg create spack help-rc@pdx.edu
```
### Paths

Chose a globally accessible location in NFS for the build cache directory,
such as /software/spack/cache.  
An artifact repository will also work well, 
such as Sonatype Nexus.

Then create/update the upstream cache.
```shell
spack env deactivate
source /software/spack/v1.1.1/share/spack/setup-env.sh
spack env activate prod
#spack buildcache push --signed --with-build-dependencies file:///software/spack/upstream
spack buildcache push --signed --update-index -j 10 file:///software/spack/upstream
```
If there has been a Nexus repo created for this,
```shell
# example
spack buildcache push --with-build-dependencies http://localhost:8081/repository/spack/
```
-->
<!--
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

## Miscellaneous
### Get back to a specific commit 
Sometimes, in order to provide stability, we will need a specific commit,
i.e. a point in time release of Spack.  It would generally help if you already 
knew what the commit was having noted it when doing package builds.  These instructions
apply equally to the Spack releases and to the packages repo.

Use ```git log``` to find the specific commit.  These will usually be a tag in the title
or the commit text will say something like 'Set the version' or 'Update spack version'.

Follow these steps once you find the specific commit, for example
go back to v1.1.0 from v1.1.1 tag. Note: not every tag is in the log, they might be
rebased out or removed intentionally.  If you want a v1.0 tag then start with a clone
of releases/v1.0 and search the log. Start with a clean clone of the release needed.
In this example we will get v1.0.1 from the releases/v1.0 branch.
``` shell
cd /software/spack
git clone --branch=releases/v1.0 https://github.com/spack/spack.git v1.0
git pull
git fetch origin
git reset --hard 17d34285729c1bb39dfbdef09c5b78d88bb9e3f9
```
Follow the rest of the installation steps above, including moving the repo.  Going back
to a point in time may involve the above steps in the package repo.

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

