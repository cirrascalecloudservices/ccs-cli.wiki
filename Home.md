Welcome to the ccs-cli wiki!

"ccs-cli" is the Cirrascale command line interface. Cirrascale cloud tenants can use ccs-cli to view/manage their Cirrascale cloud compute resources. A Cirrascale cloud api key is need to use the ccs-cli. Contact Cirrascale support for your api key.

Terms..

1. 'dedicated' - Cirrascale static compute resources on contract (no launch/terminate)
1. 'reserved' - Cirrascale ELASTIC compute resources on contract (use launch/terminate)
1. 'on-demand' - Cirrascale ELASTIC compute resources on NO contract (use launch/terminate).. billing lifecycle is tied to launch/terminate.. billing is started when compute resource is launched and billing is stopped when compute resource is terminated
1. 'active' and 'staged'
   1. dedicated compute resources are always active
   1. launched compute resources are active
   1. terminated compute resources are staged
1. 'elastic' compute resources - compute resources that use launch/terminate api
1. a 'launched' compute resource is active
1. a 'terminated' compute resource is staged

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
  graph TD;
      active;
```

"On-demand" compute resources can be active or staged:
```mermaid
  graph BT;
      staged-- "launch()" -->active;
      active-- "terminate()" -->staged;
```
Active compute resources are billed. Staged compute resources are NOT billed.

sample transcript:

<pre>
$ ccs compute
==================================================================================
 name                  site   primary_ip         billing             tenant_data 
==================================================================================
 GPUA1B2               san01  123.45.67.89/24    dedicated
</pre>

## ccs compute reserved

Query reserved on-demand compute resources. Reserved on-demand compute resources are available for launch. Reserved on-demand compute resources are NOT billed.

sample transcript:

<pre>
$ ccs compute reserved
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
 GPUC3D4  san01  123.45.67.90/24                 on-demand 
</pre>

## ccs compute launch

Launch a staged on-demand compute resource. Billing is started.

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
  "billing": "on-demand"
}

$ ccs compute
==================================================================================
 name                  site   primary_ip         billing             tenant_data 
==================================================================================
 GPUA1B2               san01  123.45.67.89/24    dedicated
 GPUC3D4               san01  123.45.67.90/24    on-demand

$ ccs compute reserved

$
</pre>

## ccs compute terminate

Terminate active on-demand compute resources. Billing is stopped.

sample transcript:

<pre>
$ ccs compute terminate name=gpuc3d4
[
  {
    "name": "GPUC3D4",
    "site": "san01",
    "primary_ip": "123.45.67.90/24",
    "tenant_data": "",
    "billing": "on-demand"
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
 GPUC3D4  san01  123.45.67.90/24                 on-demand 
</pre>

Note- terminated bare metal compute can take several minutes before becoming available for launch again

## ccs compute power-cycle

TODO
