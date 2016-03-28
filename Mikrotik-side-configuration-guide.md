Configuration needed on Mikroitk side are 3 parts:  
1. Enabling accounting  
2. Enable web-proxy  
3. Enable logging  

# Enable Accounting
This is a required configuration because the listener service will try to contact the Mikrotik and take the accounting data form it, so accounting access should be enabled.

To enable accounting, type these commands in Mikrotik terminal window (assuming 192.168.1.0/24 is your local network):  

`/ip accounting set enabled=yes account-local-traffic=yes`  
`/ip accounting web-access set accessible-via-web=yes address=192.168.1.0/24`

# Enable web-proxy
This step will allow the Mikrotik to generate the logs for HTTP requests and send them to the target listener service. Note this is only for HTTP and for now HTTPS won't work.

To have the web proxy enabled and setup, these commands will do the job (assuming 192.168.1.0/24 is your local network):  
`/ip proxy set cache-path=web-proxy1 enabled=yes src-address=192.168.1.1`  
`/ip firewall nat add action=redirect chain=dstnat comment="Redirect port 80 to port 8080 for web proxy" disabled=no dst-port=80 protocol=tcp src-address=192.168.1.0/24 to-ports=8080`  
The first command will enable the web proxy, and the second one will redirect all HTTP (port 80) traffic to the web proxy listening port (8080).  


