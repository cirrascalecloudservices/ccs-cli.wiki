# PREVIEW PREVIEW PREVIEW

Welcome to the ccs-cli wiki!

> Download: https://github.com/cirrascalecloudservices/ccs-cli

"ccs-cli" is the Cirrascale Cloud command line interface. Cirrascale cloud tenants can use ccs-cli to view/manage their Cirrascale cloud compute resources. ccs-cli uses the public-Internet-facing ccs-api on the backend. A Cirrascale cloud tenant api key is needed to use the ccs-cli. Contact Cirrascale support for your Cirrascale cloud tenant api key.

```mermaid
graph LR

subgraph e.g., user's macbook
ccs-cli[ccs-cli, e.g.,\n% ccs compute]
end

subgraph Cirrascale Cloud
ccs-api-->ccs-ctlplane-->compute+network+storage
end

ccs-cli--https-->ccs-api
```

Terms..

Cirrascale cloud compute resources come in two flavors: dedicated (static) and elastic (dynamic). Furthermore, elastic compute resources come in two sub-flavors: ondemand and reserved. All compute resource flavors can be installed and/or uninstalled. Installed means powering on and installing OS image. Uninstalled means disk-erasing and powering off.

```mermaid
graph BT
dedicated-->compute
elastic-->compute
ondemand-->elastic
reserved-->elastic
```

1. 'dedicated' - Cirrascale static compute resources on contract
1. 'elastic' - Cirrascale dynamic compute resources using launch/terminate api
   1. 'reserved' - Cirrascale ELASTIC compute resources on contract (use launch/terminate)
   1. <strike>'on-demand' - Cirrascale ELASTIC compute resources on NO contract (use launch/terminate).. billing lifecycle is tied to launch/terminate.. billing is started when compute resource is launched and billing is stopped when compute resource is terminated [tbd]</strike>
1. 'active' and 'staged': administrative states
   1. 'dedicated' compute resources are always active
   1. 'launched' compute resources are active
   1. 'terminated' compute resources are staged
1. 'installed' and 'uninstalled': operational states

"Dedicated" compute resources are always active and are always billed/metered:
```mermaid
stateDiagram
state active {
uninstalled --> installed : install()
installed --> uninstalled : uninstall()
}
```

"Elastic" compute resources use launch/terminate and can be active or staged:
```mermaid
stateDiagram
staged: staged[+uninstalled]
staged --> uninstalled : launch()
state active {
installed --> uninstalled : uninstall()
uninstalled --> installed : install()
}
active --> staged : terminate()
```
Active elastic compute resources are billed/metered (on-demand rate or reserved rate). Staged elastic compute resources are NOT billed/metered.

Active compute resources can be self-serve installed (power-on, install os image) and/or uninstalled (disk erase, power-off).

# Usage

General synopsis:
<pre>
$ ccs noun[/verb] [args...] [name=value...]
</pre>

1. noun e.g., compute
1. verb e.g., install
1. args unnamed args, e.g., gpuab12
1. name=value named args, i.e., name/value pairs, e.g., image=ubuntu/focal

TODO queries vs mutations

## ccs self

Aka whoami, can serve as a test to verify ccs-cli api key is correct.

sample transcript:

<pre>
$ ccs self
{
 "name": "acme-corp"
}
</pre>

## ccs compute

Query active compute resources administrative status.

sample transcript:

<pre>
$ ccs compute
====================================================
 name     site   status  primary_ip       billing 
====================================================
 GPUAB12  san01  active  123.45.67.89/24  dedicated
 GPUCD34  san01  active  123.45.67.90/24  dedicated
 GPUEF56  san01  active  123.45.67.91/24  dedicated
</pre>

<pre>
$ ccs compute gpuab12
====================================================
 name     site   status  primary_ip       billing 
====================================================
 GPUAB12  san01  active  123.45.67.89/24  dedicated
</pre>

## ccs compute/status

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

## ccs compute/install

Power-on compute resource(s) and install os image and ssh authorized key.

The compute resource(s) must be in the 'uninstalled' state to install.

1. image [required] the os image to install on the compute resource e.g., ubuntu/focal (use "ccs images" to get a list of available os images)
1. user_data [optional] base64-encoded cloud-init user-data, e.g., cloud-config script
1. tenant_data [optional] tenant-supplied data.. e.g., can be used to correlate this elastic compute resource back to tenant system-of-record.

sample transcripts:

<pre>
$ ccs compute/install gpuab12 image=ubuntu/focal
</pre>

<pre>
$ ccs compute/install gpuab12 image=ubuntu/focal user_data=$(cat my-user-data | base64)
</pre>

Note- Both static/dedicated and dynamic/elastic compute resources can be installed and uninstalled.

## ccs compute/uninstall

Uninstall/disk-erase and power-off compute resource(s).

The compute resource(s) must be in the 'installed' state to uninstall.

sample transcript:

<pre>
$ ccs compute/uninstall gpuab12
</pre>

Note- uninstalling compute resources can take a few minutes before becoming available for install again

## ccs compute/staged

Query staged elastic compute resources (on-demand or reserved). Staged elastic compute resources are available for launch. Staged elastic compute resources are NOT billed/metered.

sample transcript:

<pre>
$ ccs compute/staged
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
 GPUC3D4  san01  123.45.67.90/24                 reserved 
</pre>

## ccs compute/launch

Acquire compute resource, power-on and install os image and tenant ssh keys.

1. type [required] the compute resource type to acquire, e.g., a5000x8
1. image [required] the os image to install on the compute resource e.g., ubuntu/focal
1. user_data [optional] base64-encoded, e.g., cloud-init script
1. tenant_data [optional] tenant-supplied data.. e.g., can be used to correlate this elastic compute resource back to tenant system-of-record.

sample transcript:

<pre>
$ ccs compute/launch type=a5000x8 image=ubuntu/focal
{
  "name": "GPUC3D4",
  "site": "san01",
  "primary_ip": "123.45.67.90/24",
  "tenant_data": "",
  "billing": "reserved"
}

$ ccs compute
==================================================================================
 name                  site   primary_ip         billing             tenant_data 
==================================================================================
 GPUA1B2               san01  123.45.67.89/24    dedicated
 GPUC3D4               san01  123.45.67.90/24    reserved

$ ccs compute/staged

$
</pre>

## ccs compute/terminate

Release active compute resources. The compute resources state transition to staged+uninstalled. The compute resource(s) can be in any operational state (installed, uninstalled, working) to terminate.

sample transcript:

<pre>
$ ccs compute/terminate gpuc3d4
[
  {
    "name": "GPUC3D4",
    "site": "san01",
    "primary_ip": "123.45.67.90/24",
    "tenant_data": "",
    "billing": "reserved"
  }
]

$ ccs compute
==================================================================================
 name                  site   primary_ip         billing             tenant_data 
==================================================================================
 GPUA1B2               san01  123.45.67.89/24    dedicated

$ ccs compute/staged
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
 GPUC3D4  san01  123.45.67.90/24                 reserved 
</pre>

## ccs compute/user-data

Query default compute resource user-data

<pre>
$ ccs compute/user-data gpuab12
</pre>

## ccs compute/power-on
## ccs compute/power-off
## ccs compute/power-cycle

TODO

## ccs images

Get valid os images.

<pre>
% ccs images
GET https://api.cirrascale.net/images
[
  "ubuntu/focal",
  "ubuntu/jammy"
]
</pre>

# Appendix

1. "image" valid values
   1. "ubuntu/focal" ubuntu 20.04
   1. "ubuntu/jammy" ubuntu 22.04
1. "tenant_data" [optional] tenant-supplied data
   1. e.g., tenant can use this data to correlate this elastic compute resource back to tenant's system of record
   1. cirrascale ccs api does NOT interpret the contents of tenant_data in any way whatsoever
