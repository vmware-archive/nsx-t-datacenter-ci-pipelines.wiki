The following steps are required for setting up NSX for PAS and/or PKS. 
## 2. PAS Subnets


| # | PAS Subnets | IP Subnet 
|-------------|------------|------------|
|2.1|PAS Infra subnet|Non-routable (NAT) or routable <br> Used for BOSH and Ops manager <br> e.g., 192.168.10.0/24|
|2.2|PAS ERT subnet|Non-routable (NAT) or routable <br> Used by ERT components (Go routers, UAA, DB etc.) <br> e.g. 192.168.20.0/24|
|2.3| PAS Services subnet|Non-routable (NAT) or routable <br> Subnet to be used by the PAS services (such as MySQL) <br> e.g. 192.168.30.0/24|
|2.4| Container IP block | Non-routable IP block (NAT) or routable IP Block to be used to carve out subnets for the AIs networks. <br>  The size will depend on the number of containers needed to be deployed. <br> e.g. PAS containers block - 172.16.0.0/16|
|2.5|SNAT/VIP Ip pool|Routable, used in NATed deployments <br> A routable subnet to be used for the NAT addressee and LB VIPs <br> The static route (#1.8) will point to this network through the T0 HA VIP IP, or this network could be part of the T0 network if Proxy ARP is used <br> e.g. SNAT pool for PAS 10.208.40.0/24|

## 3. PKS Subnets
| # | PKS Subnets | IP Subnet|
|-------------|------------|------------|
|3.1|PKS Infra subnet|Non-routable (NAT) or routable <br> Used for BOSH and Ops manager <br> e.g., 192.168.50.0/24|
|3.2| PKS Services Subnet| Non-routable (NAT) or routable <br> USed for PKS API and Harbor <br> e.g. 192.168.60.0/24|
|3.3| Node IP block| Non-routable IP Block, IP Block to carve out subnets for the dynamically created node networks (where the masters and workers are). The size of the subnet will depend on the number of clusters needed to be deployed (/24 for each cluster). <br> e.g. PKS containers block - 172.14.0.0/16 is at least a /16 as a /24 will be taken for each name space| 
|3.4| Container IP block| Non-routable IP Block, IP Block to carve out subnets for the dynamically created namespace networks. The size of the subnet will depend on the number of containers needed to be deployed. <br> e.g. PKS containers block - 172.15.0.0/16 is at least a /16 as a /24 will be taken for each name space|
|3.5| SNAT/VIP Ip pool| Routable, used in NATed deployments <br> A routable subnet to be used for the NAT addressee and LB VIPs <br> The static route (#1.8) will point to this network through the T0 HA VIP IP (#1.5)<br> e.g. SNAT pool for PKS 10.208.50.0/24|
or this network could be part of the T0 network if Proxy ARP is used 

## 4. DNS Records
Required for later deployment of PKS and/or PAS

|#| DNS Record| Attribute|
|-------------|------------|------------|
|4.1|NSX-T manager|The NSX-T manager FQDN pointing to its management IP|
|4.2|PAS Operations manager| DNS record pointing to the PAS operations manager DNAT IP (If routed direct IP)|
|4.3|*.apps.fqdn|The record for the apps wildcard name in PAS pointing to the GoRouters  LB VIP IP |
|4.4|*.sys.fqdn|The record for the system wildcard name in PAS pointing to the GoRouters  LB VIP IP|
|4.5|PKS Operations manager|Record pointing to PKS operations manager DNAT IP (If routed direct IP)|
|4.6|PKS UAA service|Record pointing to PKS UAA DNAT IP e.g. uaa.pks<domain> (If routed direct IP)|
|4.7|PKS API service|Record pointing to PKS API Service DNAT IP e.g. api.pks<domain> (If routed direct IP)|
|-------------|------------|------------|
note - IPs for UAA (4.5) and API (4.6) are the same currently 

