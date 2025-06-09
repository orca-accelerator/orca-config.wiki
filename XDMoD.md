# Open XDMoD on Orca

## Docs
[Open XDMoD](https://open.xdmod.org/11.0/)

## Installation

### XDMoD
Open XDMoD is available on Rocky 9 as an RPM and is installed on the reporting host, i.e. 
``` shell
sudo dnf install xdmod-11.0.1-1.el8.noarch
```
You will also need Maria DB installed on the reporting host.
``` shell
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
``` shell
cd /tmp
git clone git@github.com:orca-accelerator/orca-config.git
rsync -av orca-config/xdmod /cluster
```

## Data Collection

The collection scripts run sacct to collect hourly usage statistics and store them in a text file that XDMoD can then "shred".  The script is described in [Slurm guide](https://open.xdmod.org/11.0/resource-manager-slurm.html) and listed below.
``` shell
#!/bin/bash

dt=$(date +"%Y%m%d%H%M")
TZ=UTC sacct --clusters=orca --allusers \
    --parsable2 --noheader --allocations --duplicates \
    --format jobid,jobidraw,cluster,partition,qos,account,group,gid,user,uid,\
submit,eligible,start,end,elapsed,exitcode,state,nnodes,ncpus,reqcpus,reqmem,\
reqtres,alloctres,timelimit,nodelist,jobname \
    --starttime now-1hour > /cluster/xdmod/orca${dt}.txt
```
Hourly cron jobs are run on each cluster head node.

## Data Ingest

Once the hourly data is written to text files in /cluster/xdmod on each cluster, those files are "shredded" and ingested.  The **ingest** script runs xdmod-shredder and xdmod-ingestor on the host where the XDMoD database and web pages are installed.  The script also renames and compresses the sacct text files.

## SQL Queries

Queries against the XDMoD database can be run using a cross platform SQL application such as DBeaver.  You can download the community edition from [DBeaver](https://dbeaver.io/download/) or install the package on Rocky 9.
``` shell
sudo dnf install dbeaver-ce
```

Run dbeaver-ce and connect to the database using whatever credentials have been provided, and the moddb database.  Once connected you should see the other databases, you can execute SQL queries such as this.
``` SQL
use mod_shredder;
SELECT COUNT(job_id), sum(wall_time), ROUND(AVG(node_count), 0), resource_name, date_key FROM shredded_job GROUP BY date_key, resource_name ORDER by date_key DESC;
```

The mysql command line client can also be used of course.
