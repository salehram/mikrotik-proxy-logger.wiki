Configuration needed on Mikroitk side are 3 parts:  
1. Enabling accounting  
2. Enable web-proxy  
3. Enable logging  

# Enable Accounting
This is a required configuration because the listener service will try to contact the Mikrotik and take the accounting data form it, so accounting access should be enabled.

To enable accounting, type these commands in Mikrotik terminal window (assuming 192.168.1.0/24 is your local network):  

`/ip accounting set enabled=yes account-local-traffic=yes`  
`/ip accounting web-access set accessible-via-web=yes address=192.168.1.0/24`

