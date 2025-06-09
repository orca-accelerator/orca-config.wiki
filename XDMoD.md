# Open XDMoD on Orca

## Docs
[Open XDMoD](https://open.xdmod.org/11.0/)

## Installation

### XDMoD
Open XDMoD is available on Rocky 9 as an RPM and is installed on the reporting host, i.e. 
```
sudo dnf install xdmod-11.0.1-1.el8.noarch
```
You will also need Maria DB installed on the reporting host.
```
sudo dnf install \
mariadb-connector-c-config-3.2.6-1.el9_0.noarch \
mariadb-common-10.5.27-1.el9_5.x86_64 \
mariadb-connector-c-3.2.6-1.el9_0.x86_64 \
mariadb-errmsg-10.5.27-1.el9_5.x86_64 \
mariadb-server-utils-10.5.27-1.el9_5.x86_64 \
mariadb-gssapi-server-10.5.27-1.el9_5.x86_64 \
mariadb-backup-10.5.27-1.el9_5.x86_64 \
mariadb-10.5.27-1.el9_5.x86_64 \
mariadb-server-10.5.27-1.el9_5.x86_64
```
Then follow the setup guide [here](https://open.xdmod.org/11.0/configuration.html).

### Scripts
On each cluster, scripts are stored in /cluster/xdmod, these are the collection and ingestion scripts, i.e. collect, and ingest.  The scripts can be installed by 
```
cd /tmp
git clone git@github.com:orca-accelerator/orca-config.git
rsync -av orca-config/xdmod /cluster
```

## Data Collection

The collection scripts run sacct to collect hourly usage statistics and store them in a text file that XDMoD can then "shred".  The script is described in [Slurm guide](https://open.xdmod.org/11.0/resource-manager-slurm.html) and listed below.
```
#!/bin/bash

dt=$(date +"%Y%m%d%H%M")
TZ=UTC sacct --clusters=orca --allusers \
    --parsable2 --noheader --allocations --duplicates \
    --format jobid,jobidraw,cluster,partition,qos,account,group,gid,user,uid,\
submit,eligible,start,end,elapsed,exitcode,state,nnodes,ncpus,reqcpus,reqmem,\
reqtres,alloctres,timelimit,nodelist,jobname \
    --starttime now-1hour > /cluster/xdmod/orca${dt}.txt
```

## Data Ingest