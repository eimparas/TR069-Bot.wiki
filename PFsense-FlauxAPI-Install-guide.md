## Flaux API for PFsense. 

# Install Guide. 

> Pfsense does not have a out of the box API. Our scripts require a API.

* prerequisites : Basic familiarity with shell , Some text editor installed on the PFsense box. 

* Step 1 : Launch PFsense shell (ssh to the box , then option `8` )

```
pkg add https://github.com/jaredhendrickson13/pfsense-api/releases/latest/download/pfSense-2.5-pkg-API.txz && /etc/rc.restart_webgui
```

stuff

* Step 2
Edit with a file editor the following file : 
```
/etc/fauxapi/credentials.ini
```
The format is : 

```
[<PFFAapikey_value>]
secret = <apisecret_value>
comment = <free form text field>
permit = <comma seperated set of actions permitted by this apikey> ,* will grand them all
```
These rules must be followed when selecting a key 
```

NB1: <apikey_value> and <apisecret_value> must have alphanumeric chars ONLY!
      be sure to remove /+= chars possible from a naive base64encode call
NB2: <apikey_value> MUST start with the prefix PFFA (ie. pfSense Faux API)
NB3: <apikey_value> MUST be >= 12 chars AND <= 40 chars in total length
NB4: <apisecret_value> MUST be >= 40 chars AND <= 128 chars in length
NB5: <comment> provides no function other than display
NB6: <permit> wildcard * character may be used to construct action matches
```
Generate a valid `<apikey_value>` using the following command line example:
```
  $ echo PFFA`head /dev/urandom | base64 -w0 | tr -d /+= | head -c 20`
```
 Generate a valid `<apisecret_value>` using the following command line example:

```
$ echo `head /dev/urandom | base64 -w0 | tr -d /+= | head -c 60`
```
**NOTE!** the preset `PFFAexample01` is hardcoded to be inoperative! You have to create a new set of keys. 

# Documentation 
* PFsense FlauxAPI
https://github.com/ndejong/pfsense_fauxapi
* pfSense  API Documentation https://github.com/jaredhendrickson13/pfsense-api
* pfSense Python Interface https://github.com/ndejong/pfsense_fauxapi_client_python