# PREVIEW PREVIEW PREVIEW

Welcome to the ccs-cli wiki!

> Install: https://github.com/cirrascalecloudservices/ccs-cli

"ccs-cli" is the Cirrascale Cloud command line interface. Cirrascale Cloud tenants can use ccs-cli to view/manage their Cirrascale Cloud compute resources. ccs-cli uses the public-Internet-facing ccs-api on the backend. A Cirrascale Cloud tenant api key is needed to use the ccs-cli. Contact Cirrascale support to get your Cirrascale Cloud tenant api key.

```mermaid
graph

subgraph "e.g., user's macbook"
ccs-cli["ccs-cli, e.g.,<br/>% ccs compute/get"]
end

subgraph "Cirrascale Cloud"
ccs-api-->ccs-ctlplane-->compute+network+storage
end

ccs-cli--https-->ccs-api
```

# Concepts

Compute resource "billing/metering/usage" types:
1. 'dedicated' - Cirrascale cloud compute resources on long-term contract
   1. billing/metering lifecycle is NOT tied to launch/terminate
1. 'on-demand' - Cirrascale cloud compute resources on NO contract
   1. billing/metering lifecycle is tied to launch/terminate
   1. active compute resources are billed/metered at the on-demand rate
1. 'reserved' - Cirrascale cloud compute resources on short-term/scheduled contract, e.g., MON-FRI 9am-5pm
   1. billing/metering lifecycle is tied to launch/terminate
   1. active compute resources "inside-schedule" are billed/metered at the reserved rate
   1. active compute resources "outside-schedule" are billed/metered at the on-demand rate
1. <strike>'spot' - Cirrascale cloud compute resources on NO contract, interruptable. [spare/unused capacity] [tbd]</strike>

Cirrascale-managed compute resource statuses:
1. 'rental' the compute resource is considered 'turned over' to the tenant.
   1. 'rental-*'
1. 'planned' the compute resource is NOT considered 'turned over' to the tenant.
   1. 'planned-*'

Compute resource tenant-managed admin statuses (managed w/launch and terminate):
1. 'active' and 'staged': admin statuses
   1. launching a compute resource transitions the compute resource status to 'active'.. billing/metering is started
   1. terminating a compute resource transitions the compute resource status to 'staged'.. billing/metering is stopped
1. admin status changes DO affect billing/metering

Compute resource tenant-managed operational statuses (managed w/install and uninstall):
1. '+installed', '+uninstalled', '+working', '+failure': operational status
1. operational status changes DO NOT affect billing/metering

Cirrascale Cloud compute resources can be administratively launched (activated) and administratively terminated (deactivated), and can be operationally installed and operationally uninstalled:

```mermaid
stateDiagram
state staged { (uninstalled) }
state active {
installed --> uninstalled : uninstall()
uninstalled --> installed : install()
}
staged --> uninstalled : launch()
active --> staged : terminate()
```
Active compute resources are billed/metered (on-demand rate or spot rate). Staged compute resources are NOT billed/metered.

Active compute resources can be:
   1. self-serve installed (power-on and then install os image)
   1. self-serve uninstalled (secure-disk-erase and then power-off).
   1. self-serve power-reset

# Usage

General synopsis:
<pre>
$ ccs &lt;type/verb&gt; [resources...] [name=value...]
</pre>

1. type/verb: e.g., compute/install
1. resources: unnamed args, e.g., gpuab12
1. name=value: named args, i.e., name/value pairs, e.g., image=ubuntu/focal

TODO queries vs mutations

## help

Get ccs-cli help.

<pre>
ccs
</pre>
or
<pre>
ccs help
</pre>

examples:

<pre>
$ ccs
billing/get
compute/get [deviceNames...] [status=]
compute/images/get
compute/install [deviceNames...] image= [user_data=]
compute/launch [deviceNames...]
compute/power-reset [deviceNames...]
compute/scripts/get [args...] data=
compute/terminate [deviceNames...]
compute/uninstall [deviceNames...]
compute/user-data/get [deviceNames...]
etc/hosts/get [private=0]
get
help/get
self/get
ssh/authorized-keys/get
ssh/config/get [private=0]
</pre>

## self

Get Cirrascale cloud tenant identity, aka whoami.

sample transcript:

<pre>
$ ccs self
{
 "name": "acme-corp"
}
</pre>

1. patterns - authorized 'ant' path patterns..
   1. e.g., "/**" is 'full' access
   1. e.g., "/**/get" is 'read-only' access

## compute/get

Query compute resources.

<pre>
ccs compute/get [resourceNames...]
</pre>

1. resourceNames: the compute resource names to query
   1. if no compute resource names are given then all compute resources are queried for config
   1. else the given compute resources are queried for config and status

examples:

<pre>
$ ccs compute/get
{"name":"GPUAB12","site":"san01","location":"8 (S1-F1-R22-C04)","type":"4u-8xgpu-4028gr","billing":"dedicated","state":"rental","status":"active","addresses":["123.45.67.89/24"]}
{"name":"GPUCD34","site":"san01","location":"8 (S1-F1-R22-C05)","type":"4u-8xgpu-4028gr","billing":"dedicated","state":"rental","status":"active","addresses":["123.45.67.90/24"]}
{"name":"GPUEF56","site":"san01","location":"8 (S1-F1-R22-C06)","type":"4u-8xgpu-4028gr","billing":"dedicated","state":"rental","status":"active","addresses":["123.45.67.91/24"]}
</pre>

<pre>
$ ccs compute/get gpuab12
{"name":"GPUAB12","site":"san01","location":"8 (S1-F1-R22-C04)","type":"4u-8xgpu-4028gr","billing":"dedicated","state":"rental","status":"active+installed","addresses":["123.45.67.89/24"]}
</pre>

1. config "state"
   1. "rental" this is the 'good' steady-state.. the machine is turned-over and is 'up' from ccs perspective
   1. "rental-*" these are bad states.. the machine is turned-over but is 'down' from ccs perspective
   1. "planned" and "planned-*".. these are good transient states.. the machine is in the process of being turned-over
1. operational "status"
   1. "+installed" steady state.. machine is powered on and os image installed
   1. "+uninstalled" steady state.. machine is powered off and secure-disk-erased
   1. "+working" transient state.. either working toward +installed or working toward +uninstalled
   1. "+failure" steady state.. machine is in a failure state and requires cirrascale help/support
1. image the installed os image, e.g, ubuntu/focal
1. power.. on or off (or error)
1. cpu
1. memory
1. network
1. storage

operational status (here 'active') is augmented w/deep operational status (here '+installed')

> Note- deep operational status is subject to ccs-api throttle

## compute/launch

Activate/launch currently staged (inactive) compute resources. The compute resources' status transition to active+uninstalled. Billing/metering is started.

<pre>
ccs compute/launch [resourceNames...]
</pre>

1. <strike>type [required] the compute resource type to acquire, e.g., a5000x8</strike>
1. <strike>tenant_data [optional] tenant-supplied data.. e.g., can be used to correlate this elastic compute resource back to tenant system-of-record.</strike>

examples:

<pre>
$ ccs compute/launch gpuc3d4
{
  "name": "GPUC3D4",
  "site": "san01",
  "type": "4u-8xgpu-4028gr",
  "status": "active",
  "billing": "reserved",
  "primary_ip": "123.45.67.90/24",
  "tenant_data": ""
}
</pre>

## compute/terminate

Deactivate/terminate currently active compute resources. The compute resources' status transition to staged+uninstalled. Billing/metering is stopped.

<pre>
ccs compute/terminate [resourceNames...]
</pre>

examples:

<pre>
$ ccs compute/terminate gpuc3d4
[
  {
    "name": "GPUC3D4",
    "site": "san01",
    "type": "4u-8xgpu-4028gr",
    "status": "staged",
    "billing": "reserved",
    "primary_ip": "123.45.67.90/24",
    "tenant_data": "",
  }
]
</pre>

## compute/install

Power-on compute resource(s) and install os image and ssh authorized key(s). Does NOT affect billing/metering.

<pre>
ccs compute/install [resourceNames...] image= [user_data=]
</pre>

1. resourceNames [required] the compute resources to install
1. image [required] the os image to install on the compute resource e.g., ubuntu/focal (use "ccs compute/images/get" to get a list of available os images)
1. user_data [optional] base64-encoded cloud-init user-data, e.g., cloud-config script.. if not provided then default Cirrascale-managed user_data is used (use "compute/user-data" to get default user_data)

Compute resources status must be `active+uninstalled` to install.

examples:

Install gpuab12 using default user-data:
<pre>
$ ccs compute/install gpuab12 image=ubuntu/focal
</pre>

Install gpuab12 using tenant-provided user-data:
<pre>
$ ccs compute/install gpuab12 image=ubuntu/focal user_data="$(cat my-user-data.yaml | base64)"
</pre>

> Note- note the double quotes!! ^^

> ProTip- use 'yq' to validate cloud-init user-data yaml syntax, and u can use Canonical "Multipass" to conveniently launch vms on your local computer to test cloud-init scripts

## compute/uninstall

Uninstall/secure-disk-erase and power-off compute resource(s). Does NOT affect billing/metering.

<pre>
ccs compute/uninstall [resourceNames...]
</pre>

Compute resources status must be `active` to uninstall.

Invoking compute/uninstall on `active+uninstalled` compute resources is effectively a no-op and returns success.

1. resourceNames [required] the compute resources to uninstall

sample transcript:

<pre>
$ ccs compute/uninstall gpuab12
</pre>

> Note- Uninstalling compute resources can take a few minutes for secure-disk-erase before becoming available again for install.

## compute/user-data/get

<pre>
ccs compute/user-data/get [resourceNames...]
</pre>

Query default Cirrascale-managed compute resource user-data.

TODO further explain

examples:
<pre>
$ ccs compute/user-data gpuab12
</pre>

## compute/power-cycle
## compute/power-on
## compute/power-off
## compute/power-reset

Power-reset performs a soft reset (think ctrl-alt-del in DOS).

<pre>
ccs compute/power-reset [resourceNames...]
</pre>

examples:

<pre>
$ ccs compute/power-reset gpuab12
</pre>

> Note- It can take a few minutes for a machine to come back up after power-reset.

TODO

## compute/power-status

Query bmc for power status.

Examples:

<pre>
% ccs compute/power-status gpuab12
# GPUAB12
Chassis Power is off
</pre>

## compute/images/get

Query compute image values.

<pre>
% ccs compute/images/get
GET https://api.cirrascale.net/compute/images
[
  "ubuntu/focal",
  "ubuntu/jammy"
]
</pre>

## compute/scripts [EXPERIMENTAL]

Cirrascale curated set of helper scripts.

ccs compute/scripts/get

## computevm/get

TODO

## network/get [BETA]

query tenant network

<pre>
$ ccs network
</pre>

## billing/get [BETA]

Get current billing/usage report.

<pre>
ccs billing/get [status=]
</pre>

sample:

<pre>
$ ccs billing/get
GET https://api.cirrascale.net/billing
...
</pre>

<pre>
$ ccs billing/get status=active
GET https://api.cirrascale.net/billing?status=active
...
</pre>

Billing granularity is per-minute. It can take up to one-minute for usage to appear in the billing report.

## ssh/authorized-keys/get

tbd

# Appendix

Notes:
1. "tenant_data" [optional] tenant-supplied data
   1. e.g., tenant can use this data to correlate this elastic compute resource back to tenant's system of record
   1. cirrascale ccs api does NOT interpret the contents of tenant_data in any way whatsoever

TODO:
1. paging.. start, limit
1. need to use 'site', e.g., site=san01
1. api filtering vs client filtering
