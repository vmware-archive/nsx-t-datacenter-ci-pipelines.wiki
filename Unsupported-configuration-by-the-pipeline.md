The following capabilities are not supported in this version of the Pipeline and are planned for future deployments. <br> 

* BGP – This pipeline yet to support BGP configuration and only supports static route deployment. If BGP is a requirement, deploy the pipeline with static route config and manually configure BGP.

* Multi-rack spine leaf configuration – If the edges and clusters are deployed in multiple racks with separate L3 domains the pipeline currently does not support attaching different VTEP uplink profiles to different clusters and edges. To fix after the pipeline is deployed create the additional VTEP pools and uplink profiles and assign them to the clusters

* Concourse is not supported on Redhat due to kernel compatibility. Use Ubuntu or equivalent. 
