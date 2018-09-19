This Concourse pipeline (can be found here: https://github.com/vmware/nsx-t-datacenter-ci-pipelines) runs a set of tasks and jobs to deploy NSX-T, you can choose to run it on an existing concourse server or you can use the docker image which deploys everything for you including concourse server and the pipeline itself. In the Git repository, we also provide a template parameter files to create all the necessary “plumbing” to run Pivotal PAS and PKS on it. This project is utilizing a set of Ansible scripts created by the VMware NSBU (can be found here: https://github.com/vmware/ansible-for-nsxt), the pipeline takes the config parameters defined by the user in the pipeline’s parameter file, and populates the Ansible scripts accordingly and runs them.
Anyone can use this pipeline, either as is or utilize its code to build for your own needs. The project is opensource so feel free to submit issues, feature requests, and contributions to the GIT repo. 
The pipeline achieves the following tasks:
•	Deploys the VMware NSX-T Manager OVA image, Controller and Edge appliances are deployed using the manager API
•	Configures the Controller cluster and register the controllers with NSX manager
•	Configures host switches, uplink profiles, transport zones (VLAN and Overlay)
•	Configure the Edges and ESXi Hosts as transport nodes
•	Creates T0 Router (one per run, in HA VIP mode) with an uplink and static route
•	Creates and configures T1 Routers with nested logical switches and ports (sample parameters file has a template for PKS and PAS) 
•	NAT Rules setup (sample parameters file has a template for PKS and PAS)
•	Creates an IP Pools (usually used for the containers) and IP Blocks (usually used for routed IPs) 
•	Creates and sets up the load balancing
•	Self-signed cert generation and registration against NSX-T Manager using FQDN
•	HA Spoofguard Switching Profile creation

If using the sample parameters file which holds the networking template for PAS and PKS you can also combine this pipeline with the PAS and PKS pipelines for NSX-There (We will add a section on combining the three soon) https://github.com/sparameswaran/nsx-t-ci-pipeline
