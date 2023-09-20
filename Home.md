Welcome to the ccs-cli wiki!

"ccs-cli" is the Cirrascale command line interface. Cirrascale cloud tenants can use ccs-cli to view/manage their Cirrascale cloud compute resources. A Cirrascale cloud api key is need to use the ccs-cli. Contact Cirrascale support for your api key.

Terms..

1. 'dedicated' - Cirrascale static compute resources on contract (no launch/terminate)
1. 'elastic' - compute resources that use launch/terminate api
   1. 'reserved' - Cirrascale ELASTIC compute resources on contract (use launch/terminate)
   1. <strike>'on-demand' - Cirrascale ELASTIC compute resources on NO contract (use launch/terminate).. billing lifecycle is tied to launch/terminate.. billing is started when compute resource is launched and billing is stopped when compute resource is terminated [tbd]</strike>
1. 'active' and 'staged'
   1. 'dedicated' compute resources are always active
   1. 'launched' compute resources are active
   1. 'terminated' compute resources are staged

# 1 Install

## Mac

<pre>
brew install python3
pip3 install git+https://github.com/cirrascalecloudservices/ccs-cli --force-reinstall
</pre>

and then add CCS_KEY to ~/.zshenv

## Linux

<pre>
sudo apt install python3-pip
sudo pip3 install git+https://github.com/cirrascalecloudservices/ccs-cli --force-reinstall
</pre>

and then add CCS_KEY to /etc/environment

## Windows

1. Install git from https://git-scm.com/download/win
2. Install python
   1. if installing python from https://www.python.org/downloads then be sure to check "Add python to path"
   1. if installing python from windows app store then be sure to add pip path to windows path using "advanced system settings" -> "environment variables"

<pre>
pip install git+https://github.com/cirrascalecloudservices/ccs-cli --force-reinstall
</pre>

and then add CCS_KEY using "advanced system settings" -> "environment variables"

# 2 Usage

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

Query active compute resources.

"Dedicated" compute resources are always active and are always billed:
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
staged --> installed : launch()
state active {
uninstalled --> installed : install()
installed --> uninstalled : uninstall()
}
active --> staged : terminate()
```
Active elastic compute resources are billed (metered?). Staged elastic compute resources are NOT billed (NOT metered?).

sample transcript:

<pre>
$ ccs compute
==================================================================================
 name                  site   primary_ip         billing             tenant_data 
==================================================================================
 GPUA1B2               san01  123.45.67.89/24    dedicated
</pre>

## ccs compute reserved

Query staged reserved elastic compute resources. Staged reserved elastic compute resources are available for launch. Staged reserved elastic compute resources are NOT billed.

sample transcript:

<pre>
$ ccs compute reserved
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
 GPUC3D4  san01  123.45.67.90/24                 reserved 
</pre>

## ccs compute launch

Launch a staged elastic compute resource.

1. type [required] the compute resource type requested, e.g., a5000x8
1. image [required] the os image to install on the compute resource e.g., ubuntu/focal
1. user_data [optional] base64-encoded
1. tenant_data [optional] base64-encoded

sample transcript:

<pre>
$ ccs compute launch type=a5000x8 image=ubuntu/focal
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

$ ccs compute reserved

$
</pre>

## ccs compute terminate

Terminate active elastic compute resources.

sample transcript:

<pre>
$ ccs compute terminate name=gpuc3d4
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

$ ccs compute reserved
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
 GPUC3D4  san01  123.45.67.90/24                 reserved 
</pre>

Note- terminated bare metal elastic compute can take several minutes before becoming available for launch again

## ccs compute power-cycle

TODO
