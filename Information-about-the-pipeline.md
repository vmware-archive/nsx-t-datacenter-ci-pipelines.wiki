This Concourse pipeline runs a set of tasks and jobs to deploy NSX-T, you can choose to run it on an existing concourse server or you can use the docker image which deploys everything for you including concourse server and the pipeline itself. <br> 
In the Git repository, we also provide a template parameter files to create all the necessary “plumbing” to run Pivotal PAS and PKS using the deployed NSX framework.<br>
This project is utilizing a set of Ansible scripts created by the VMware NSBU (can be found here: https://github.com/vmware/ansible-for-nsxt), the pipeline takes the config parameters defined by the user in the pipeline’s parameter file, and populates the Ansible scripts accordingly and runs them. <br>
Anyone can use this pipeline, either as is or utilize its code to build for your own needs. The project is opensource so feel free to submit issues, feature requests, and contributions to the GIT repo. <br>
The pipeline achieves the following tasks: <br>
•	Deploys the VMware NSX-T Manager OVA image, Controller and Edge appliances are deployed using the manager API <br>
•	Configures the Controller cluster and register the controllers with NSX manager <br>
•	Configures host switches, uplink profiles, transport zones (VLAN and Overlay) <br>
•	Configure the Edges and ESXi Hosts as transport nodes <br>
•	Creates T0 Router (one per run, in HA VIP mode) with an uplink and static route <br>
•	Creates and configures T1 Routers with nested logical switches and ports (sample parameters file has a template for PKS and PAS) <br>
•	NAT Rules setup (sample parameters file has a template for PKS and PAS) <br>
•	Creates an IP Pools (usually used for the containers) and IP Blocks (usually used for routed IPs) <br>
•	Creates and sets up the load balancing <br>
•	Self-signed cert generation and registration against NSX-T Manager using FQDN <br>
•	HA Spoofguard Switching Profile creation <br>
<br>

If using the sample parameters file which holds the networking template for PAS and PKS you can also combine this pipeline with the PAS and PKS pipelines for NSX-There (We will add a section on combining the three soon) <br> https://github.com/sparameswaran/nsx-t-ci-pipeline
