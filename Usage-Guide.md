EAPHammer is designed to be easy to use, so you should be able to get pretty far using the example based documentation that makes up most of this Readme.

### EAPHammer has four modes of operation:

`--cert-wizard` - Use this flag to create a new RADIUS cert for your AP (needed for any attack that involves EAP). See: _**I - x.509 Certificate Generation**_

`--creds` - Harvest RADIUS credentials using rogue access point attack. See: _**II - Stealing RADIUS Credentials Using EAPHammer**_

`--hostile-portal` - Rapidly steal active directory credentials, perform indirect wireless pivots. See: _**III - Stealing AD Credentials Using Hostile Portal Attacks**_ and _**IV - Indirect Wireless Pivots**_

`--captive-portal` - Force clients to connect to a captive portal. See: V - Performing Captive Portal Attacks.
Further documentation for each one of these modes can be found in the sections referenced in the list above. You can access EAPHammer's built in help menus by using either the -h or -hh flags as shown below:

### display basic help
`./eaphammer -h`

### display advanced help
`./eaphammer -hh`