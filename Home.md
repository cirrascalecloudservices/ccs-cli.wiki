Welcome to the ccs-cli wiki!

# Install

# Usage

## ccs self

aka whoami

example:

<pre>
% ccs self
</pre>

<pre>
{
 "name":"acme-corp"
}
</pre>

## ccs compute

query compute resources

example:

<pre>
$ ccs compute
==================================================================================
 name                  site   primary_ip         billing             tenant_data 
==================================================================================
 GPUA1B2               san01  123.45.67.89/24    dedicated
</pre>

## ccs compute launch

launch a reserved/on-demand compute resource

## ccs compute terminate

terminate a reserved/on-demand compute resource

## ccs compute reserved

query reserved compute resources
