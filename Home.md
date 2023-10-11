# PREVIEW PREVIEW PREVIEW

Welcome to the ccs-cli wiki!

> Download: https://github.com/cirrascalecloudservices/ccs-cli

"ccs-cli" is the Cirrascale Cloud command line interface. Cirrascale cloud tenants can use ccs-cli to view/manage their Cirrascale cloud compute resources. ccs-cli uses the public-Internet-facing ccs-api on the backend. A Cirrascale cloud tenant api key is needed to use the ccs-cli. Contact Cirrascale support for your Cirrascale cloud tenant api key.

```mermaid
graph

subgraph e.g., user's macbook
ccs-cli[ccs-cli, e.g.,\n% ccs compute]
end

subgraph Cirrascale Cloud
ccs-api-->ccs-ctlplane-->compute+network+storage
end

ccs-cli--https-->ccs-api
```

Terms..

Compute resource "usage" types:
1. 'dedicated' - Cirrascale cloud compute resources on long-term contract
   1. billing/metering lifecycle is NOT tied to launch/terminate
1. 'reserved' - Cirrascale cloud compute resources on short-term/scheduled contract, e.g., MON-FRI 9am-5pm
   1. billing/metering lifecycle is tied to launch/terminate
   1. launched/active compute resources "in-schedule" are billed/metered at the reserved rate
   1. launched/active compute resources "outside-schedule" are billed/metered at the on-demand rate
1. 'on-demand' - Cirrascale cloud compute resources on NO contract
   1. billing/metering lifecycle is tied to launch/terminate
   1. launched/active compute resources are billed/metered at the on-demand rate
1. <strike>'spot' - [tbd]</strike>

Compute resource admin states:
1. 'active' and 'staged': admin states
   1. launching a compute resource transitions the compute resource state to 'active'.. billing/metering is started
   1. terminating a compute resource transitions the compute resource state to 'staged'.. billing/metering is stopped
1. admin state changes affect billing/metering

Compute resource operational states:
1. '+installed', '+uninstalled', '+working': operational states
1. operational state changes DO NOT affect billing/metering

Cirrascale cloud compute resources use launch/terminate and can be active or staged:
```mermaid
stateDiagram
state staged { +uninstalled }
state active {
installed --> uninstalled : uninstall()
uninstalled --> installed : install()
}
staged --> uninstalled : launch()
active --> staged : terminate()
```
Active compute resources are billed/metered (reserved rate, on-demand rate or spot rate). Staged compute resources are NOT billed/metered.

Active compute resources can be:
   1. self-serve installed (power-on, install os image)
   1. self-serve uninstalled (secure disk erase, power-off).
   1. self-serve power-reset

# Usage

General synopsis:
<pre>
$ ccs path [args...] [name=value...]
</pre>

1. path: action, e.g., compute/install
1. args: unnamed args, e.g., gpuab12
1. name=value: named args, i.e., name/value pairs, e.g., image=ubuntu/focal

TODO queries vs mutations

## self

Aka whoami, can serve as a test to verify ccs-cli api key is correct.

sample transcript:

<pre>
$ ccs self
{
 "name": "acme-corp"
}
</pre>

## compute

Query compute resources.

<pre>
ccs compute [deviceNames...] [status=0]
</pre>

1. deviceNames: the compute resource names to query
   1. if no compute resource names are given then all compute resources are queried
1. status: set non-zero for deep operational status

examples:

<pre>
$ ccs compute
=======================================================================
 name     site   type             status  billing    primary_ip 
=======================================================================
 GPUAB12  san01  4u-8xgpu-4028gr  active  dedicated  123.45.67.89/24 
 GPUCD34  san01  4u-8xgpu-4028gr  active  dedicated  123.45.67.90/24 
 GPUEF56  san01  4u-8xgpu-4028gr  active  dedicated  123.45.67.91/24 
</pre>

<pre>
$ ccs compute gpuab12
=======================================================================
 name     site   type             status  billing    primary_ip 
=======================================================================
 GPUAB12  san01  4u-8xgpu-4028gr  active  dedicated  123.45.67.89/24 
</pre>

<pre>
$ ccs compute gpuab12 status=1
====================================================================================================================================================
 name     site   type             status            billing    primary_ip       image         power  cpu                              memory   storage 
====================================================================================================================================================
 GPUAB12  san01  4u-8xgpu-4028gr  active+installed  dedicated  123.45.67.89/24  ubuntu/focal  on     Intel(R) Xeon(R) CPU E5-2630 v4  128 GiB  1.3 TB
</pre>

1. operational state
   1. "+installed" steady state.. machine is powered on and os image installed
   1. "+uninstalled" steady state.. machine is powered off and disks erased
   1. "+working" transient state
1. image the installed os image, e.g, ubuntu/focal
1. power.. on or off (or error)
1. cpu
1. memory
1. storage

admin status (here 'active') is augmented w/operational status (here '+installed')

> Note- deep status is subject to throttle

## compute/status

<strike>
Query active compute resources deeper operational status.

1. state
   1. "+installed" steady state.. machine is powered on and os image installed
   1. "+uninstalled" steady state.. machine is powered off and disks erased
   1. "+working" transient state
1. image the installed os image, e.g, ubuntu/focal
1. power.. on or off (or error)
1. cpu
1. memory
1. storage

<pre>
$ ccs compute/status gpuab12
=====================================================================================================================================================================
 name     site   type             status            primary_ip         tenant_data  billing    image         power  cpu                              memory   storage 
=====================================================================================================================================================================
 GPUAB12  san01  4u-8xgpu-4028gr  active+installed  123.45.67.89/24                 dedicated  ubuntu/focal  on     Intel(R) Xeon(R) CPU E5-2630 v4  128 GiB  1.3 TB 
</pre>
</strike>

## compute/launch

Activate currently staged compute resources. The compute resources state transition to active+uninstalled.

1. type [required] the compute resource type to acquire, e.g., a5000x8
1. tenant_data [optional] tenant-supplied data.. e.g., can be used to correlate this elastic compute resource back to tenant system-of-record.

sample transcript:

<pre>
$ ccs compute/launch type=a5000x8
{
  "name": "GPUC3D4",
  "site": "san01",
  "type": "4u-8xgpu-4028gr",
  "status": "active",
  "primary_ip": "123.45.67.90/24",
  "tenant_data": "",
  "billing": "reserved"
}
</pre>

## compute/terminate

Deactivate currently active compute resources. The compute resources state transition to staged+uninstalled. The compute resource(s) can be in any operational state (+installed, +uninstalled, +working) to terminate.

sample transcript:

<pre>
$ ccs compute/terminate gpuc3d4
[
  {
    "name": "GPUC3D4",
    "site": "san01",
    "type": "4u-8xgpu-4028gr",
    "status": "staged",
    "primary_ip": "123.45.67.90/24",
    "tenant_data": "",
    "billing": "reserved"
  }
]
</pre>

## compute/install

Operational power-on compute resource(s) and install os image and ssh authorized key.

The compute resource(s) must be in the 'uninstalled' state to install.

1. image [required] the os image to install on the compute resource e.g., ubuntu/focal (use "ccs compute/images" to get a list of available os images)
1. user_data [optional] base64-encoded cloud-init user-data, e.g., cloud-config script

sample transcripts:

<pre>
$ ccs compute/install gpuab12 image=ubuntu/focal
</pre>

<pre>
$ ccs compute/install gpuab12 image=ubuntu/focal user_data=$(cat my-user-data | base64)
</pre>

Note- Both static/dedicated and dynamic/elastic compute resources can be installed and uninstalled.

## compute/uninstall

Operational uninstall/secure-disk-erase and power-off compute resource(s).

The compute resource(s) must be in the '+installed' state to uninstall.

sample transcript:

<pre>
$ ccs compute/uninstall gpuab12
</pre>

> Note- Uninstalling compute resources can take a few minutes for secure-disk-erase before becoming available again for install.

## compute/user-data

Query default compute resource user-data

TODO further explain

<pre>
$ ccs compute/user-data gpuab12
</pre>

## compute/power-on
## compute/power-off
## compute/power-reset

TODO

## compute/images

Query compute image values.

<pre>
% ccs compute/images
GET https://api.cirrascale.net/compute/images
[
  "ubuntu/focal",
  "ubuntu/jammy"
]
</pre>

## billing [BETA]

Get current billing/usage report.

<pre>
$ ccs billing
GET https://api.cirrascale.net/billing
...
</pre>

# Appendix

Notes:
1. "tenant_data" [optional] tenant-supplied data
   1. e.g., tenant can use this data to correlate this elastic compute resource back to tenant's system of record
   1. cirrascale ccs api does NOT interpret the contents of tenant_data in any way whatsoever

Known issues:
1. need to use 'site', e.g., site=san01
