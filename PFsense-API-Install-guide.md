# Install Guide. 

> Pfsense does not have a out of the box API. Our scripts require a API.

* prerequisites : Basic familiarity with shell , Some text editor installed on the PFsense box. 

* Step 1 : Launch PFsense shell (ssh to the box , then option `8` )

run: 

```
pkg add https://github.com/jaredhendrickson13/pfsense-api/releases/latest/download/pfSense-2.5-pkg-API.txz && /etc/rc.restart_webgui
```

