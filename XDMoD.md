# Open XDMoD on Orca

## Introduction

OpenXDMoD takes performance and usage data from the resources manager and 
scheduler, in our case Slurm, and aggregates the data into various tables in 
the database.  XDMoD uses different terms for the standard ELT (extract, load, 
transform) processes.  Collect is extract, shred is load, and ingest is 
transform.  Collection runs a script to extract data from Slurm using the 
'sacct' command (see the collect script).  The xdmod-shredder takes the CSV 
text files from sacct and loads then to a staging database (mod_shredder).  
xdmod-ingest uses the data from the shredder to build the data warehouse fact 
and dimension tables in the various other databases.

Due to a feature of Slurm, start and end times can be the same.  During 
ingestion XDMoD does calculations on these times and will throw a division by 
zero error from the database.  To prevent that error, there is a custom Python 
script (fix_elapsed.py) that is in the shred pipe line script to find elapsed 
time of zero and add 1 second to the end time.

## Docs
[Open XDMoD](https://open.xdmod.org/11.0/)

## Installation

### UV
UV is a Python package manager and runtime environment required for the Python 
script mentioned in the Introduction.

``` shell
cd /tmp
wget https://releases.astral.sh/github/uv/releases/download/0.11.3/uv-x86_64-unknown-linux-gnu.tar.gz
tar xf uv-x86_64-unknown-linux-gnu.tar.gz
mv uv-x86_64-unknown-linux-gnu/* /usr/local/bin
rmdir uv-x86_64-unknown-linux-gnu
```

### Directory structure

Install the collection and ingest scripts on xdmod.rc.pdx.edu
``` shell
mkdir -p /orcacluster/xdmod
mkdir -p /coeuscluster/xdmod
cd /tmp
git clone git@github.com:orca-accelerator/orca-config.git
cp orca-config/xdmod/* /orcacluster/xdmod
cd /coeuscluster/xdmod
ln -s /orcacluster/xdmod/* .
```

### XDMoD
Open XDMoD is available on Rocky 9 as an RPM and is installed on the reporting 
host, i.e. 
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
Then follow the setup guide 
[here](https://open.xdmod.org/11.0/configuration.html).
```
========================================================================
Open XDMoD Setup
========================================================================

1) General Settings
2) Database Settings
3) Organization
4) Resources
5) Create Admin User
6) Hierarchy
7) Data Warehouse Batch Export
8) Automatically Check for Updates
q) Quit

Select an option (1, 2, 3, 4, 5, 6, 7, 8, q): 

```

### Cluster Configuration

During the setup process you will need to identify the clusters that where data 
will be collected.  In the menu shown above, option 4 is where cluster 
resources are defined.
```
========================================================================
Resources Setup
========================================================================

1) Add a new resource
2) List entered resources
s) Save (and return to main menu)

Select an option (1, 2, s): 
```
When defining a resource you will need define the type of resource, probably 
HPC.  Also you will need to give it name, this name will be used to identify 
the resource where data was collected for the "shred" step.  The next part of 
the configuration defines how many and what type of resources are available, 
i.e. CPU versus GPU.

### Scripts
On each cluster, scripts are stored in /cluster/xdmod, these are the collection 
and ingestion scripts, i.e. collect, and ingest.  The scripts can be installed 
by 
``` shell
cd /tmp
git clone git@github.com:orca-accelerator/orca-config.git
rsync -av orca-config/xdmod /cluster
```

## Data Collection

The collection scripts run sacct to collect hourly usage statistics and store 
them in a text file that XDMoD can then "shred".  The script is described in 
[Slurm guide](https://open.xdmod.org/11.0/resource-manager-slurm.html) and 
listed below.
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

Once the hourly data is written to text files in /cluster/xdmod on each 
cluster, those files are "shredded" and ingested.  The **ingest** script runs 
xdmod-shredder and xdmod-ingestor on the host where the XDMoD database and web 
pages are installed.  The script also renames and compresses the sacct text 
files.

## SQL Queries

Queries against the XDMoD database can be run using a cross platform SQL 
application such as DBeaver.  You can download the community edition from 
[DBeaver](https://dbeaver.io/download/) or install the package on Rocky 9.
``` shell
sudo dnf install dbeaver-ce
```

Run dbeaver-ce and connect to the database using whatever credentials have been 
provided, and the moddb database.  Once connected you should see the other 
databases, you can execute SQL queries such as below.  The mod_shredder 
database has raw data imported from the resource manager(s)).
``` SQL
use mod_shredder;
SELECT COUNT(job_id), sum(wall_time), ROUND(AVG(node_count), 0), resource_name, 
date_key FROM shredded_job GROUP BY date_key, resource_name ORDER by date_key 
DESC;
```
There is also a data warehouse (modw) with ingested data in a form suitable for 
reports.

The mysql command line client can also be used of course.

## Data Export

XDMoD has the capability of exporting data on a regular basis for sharing or 
examination offline.  Option 7 on the xdmod-setup menu will modify the 
'[data_warehouse_export]' section of /etc/xdmod/portal_settings.ini.  The 
defaults are all acceptable.  Exported files will be place in 
/var/spool/xdmod/export/.
```
========================================================================
Data Warehouse Batch Export
========================================================================

The data warehouse batch export feature allows users to create requests to
export data which is then generated by a cron job and stored on the server.
The directory where this data is stored and the duration that the data will be
retained are configurable.
```
A user would need to request an export from the web page dashboard.

Then again, you could just run an SQL query against the database, or use the 
[API](https://open.xdmod.org/11.0/data-analytics-framework.html).  The access 
token can be found in /etc/xdmod/portal_settings.ini.  There are Jupyter 
notebook examples [here](https://github.com/ubccr/xdmod-notebooks/).
