Welcome to the ccs-cli wiki!

"ccs-cli" is the Cirrascale command line interface. Cirrascale cloud tenants can use ccs-cli to view/manage their Cirrascale cloud compute resources. A Cirrascale cloud api key is need to use the ccs-cli. Contact Cirrascale support for your api key.

Terms..

1. 'dedicated' - Cirrascale compute resources on contract.. billing lifecycle is tied to contract
2. <strike>reserved - Cirrascale compute resources on a short-term contract (days, weeks).. billing is as agreed upon in contract.. billing is NOT tied to launch/terminate</strike>
3. 'on-demand' - Cirrascale compute resources on NO contract.. billing lifecycle is tied to launch/terminate.. billing is started when compute resource is launched and billing is stopped when compute resource is terminated
   1. 'reserved' .. on-demand compute resources can be optionally reserved.. tbd
4. 'active' and 'staged'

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
  graph TD;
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

## ccs compute staged

Query staged on-demand compute resources. Staged on-demand compute resources are available for launch. Staged on-demand compute resources are NOT billed.

sample transcript:

<pre>
$ ccs compute staged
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

$ ccs compute staged
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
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

$ ccs compute staged
==========================================================
 name     site   primary_ip         tenant_data  billing 
==========================================================
 GPUC3D4  san01  123.45.67.90/24                 on-demand 
</pre>

Note- terminated bare metal compute can take several minutes before becoming available for launch again

## ccs compute power-cycle

TODO
