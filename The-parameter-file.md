The following are the sections of the parameter for the pipeline (if you are running it using the Docker image it will be placed in /home/concourse/nsx_pipeline_config.yml): <br>

1. NSX Physical parameters: 

This configuration is for the vCenter where the NSX Manager and controllers will be deployed <br>
**vcenter_ip: 192.168.110.22                    <br>**
**vcenter_username: administrator@corp.local    <br>**
**vcenter_password: "VMware1!"                  <br>**
**vcenter_datacenter: RegionA01                <br>**
**vcenter_cluster: RegionA01-MGMT      #management cluster <br>**
**vcenter_datastore: iscsi   <br>**

<br>
This is the configuration for the NSX manager networking 
<br>

**mgmt_portgroup: 'ESXi-RegionA01-vDS-COMP'**     <br>
**dns_server: 192.168.110.10** <br>
**dns_domain: corp.local.io** <br>
**ntp_servers: time.vmware.com** <br>
**default_gateway: 192.168.110.1** <br>
**netmask: 255.255.255.0** <br>

nsx_image_webserver: "http://192.168.110.11:40001"

The nsx_image_webserver is where you placed the files. It can either be the auto-deployed nginx by the nsx-t-concourse docker image, or any other web server that you placed the files in






   

