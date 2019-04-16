The "nsx-t-ci-pipeline" Docker image automatically performs the following tasks: <br>
* If the NSX-T and OVFTool bits are not detected in /home/concourse folder the Docker image will download them automatically using the [vmw-cli](https://github.com/apnex/vmw-cli) project
* Deploys NGINX and to serve the bits to the pipeline <br>
* Deploys Concourse <br>
* Registres the pipeline and unpauses it <br>
By performing these tasks automatically the Docker image saves you on time running these repetitive tasks. <br>
But, if you have an existing concourse server that you want to run the pipeline from, you can skip this page and go straight to page "[Configuring the pipeline to run on an existing Concourse server](https://github.com/vmware/nsx-t-datacenter-ci-pipelines/wiki/Configuring-the-pipeline-to-run-on-an-existing-Concourse-server)" <br>
If you are planning on using this docker image to download the bits, make sure to comment out the file names in the parameter file for the NSX manager ova and the OVFTool, this is because the Docker image will take care of serving the file for you. The parameter file section should look as follows: <br> 
![](https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/Wiki-files/Wiki%20images/2019-03-15%2010_54_30-pipeline-1%20-%20Remote%20Desktop%20Connection.jpg?raw=true)

## Jumpbox requirements<br>
* Note * Concourse is not supported on Redhat. Please use Ubuntu or equivilant  
2. Install Docker-ce https://docs.docker.com/install/linux/docker-ce/ubuntu/ 
3. Create /home/concourse directory (sudo mkdir –p /home/concourse). In this folder create the parameter file names: nsx_pipeline_config.yml. <br> This YAML file should contains the required parameters to run the pipeline. Sample config files for PAS or PKS or both can be found at: https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/master/pipelines/sample-params.yml <br> See page "The parameter file” for an explanation about the different parameters <br>
4. The docker image downloads NSX manager OVA and the OVF tool automatically to /home/concourse, and will always download the latest version of these files. For this purpose the docker image initiates vmw-cli which downloads binaries from my.vmware.com website automatically (a project by Andrew Obersnel https://github.com/apnex/vmw-cli) if you want to download the files manually and skip the step for the automatic download,  download and place  the following two files in to /home/concourse directory: <br>
a.	ovftool (example: VMware-ovftool-4.3.0-9158644-lin.x86_64.bundle). <br>
b.	NSX Manager OVA file. <br>
5. Obtain the Docker image for the version of NSX-T you are installing from the appropriate brnach. The Master branch will always deploy the latest <br>
e.g: <br>
NSX-T 2.3: wget https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/nsxt_2.3.0/docker_image/nsx-t-install-03252019.tar?raw=true <br>
NSX-T 2.4: wget https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/nsxt_2.4.0/docker_image/nsx-t-install-03252019-ua.tar?raw=true <br>

## Deploying the NSX-T Pipeline using the docker image <br>
5. Load the docker image <br>
_docker load -i <file name .atr>_
6. Start the docker container with the following command <br> 
<br>
docker run -d -v /var/run/docker.sock:/var/run/docker.sock -v /home/concourse:/home/concourse -e CONCOURSE_URL="(http://jumpbox_ip):8080" -e EXTERNAL_DNS="dns server for concourse" -e IMAGE_WEBSERVER_PORT=40001 -e VMWARE_USER='MyVMware user to download bits' -e VMWARE_PASSWORD='MyVMware user password' nsx-t-install <br> <br>
<br>
If you want to download a specific version of NSX-T such as NSX-T 2.4, append the following to the command _-e NSXT_VERSION=2.4.0_ <br>
<br>
a.	Set the CONCOURSE_URL parameter to http://<host_ip>:8080 (host_ip is the IP address of the primary NIC of the VM running the Docker container (example: 10.85.99.130); it is not the loopback address. <br>
b.	Set –DNS to the DNS server that will be used by the docker image <br>
c.	Set EXTERNAL_DNS to the DNS server that will be used by concourse garden containers <br> 
d.	Set 	IMAGE_WEBSERVER_PORT to the port number provided in the  nsx_pipeline_config.yml parameter nsx_image_webserver (recommendation: 40001).<br>
Docker container will start the Concourse Docker (Concourse CI running in a Docker container) (https://github.com/concourse/concourse-docker) which creates three Concourse containers (1 database, one web, and one worker container) and one nginx webserver container; it consists of one Concourse pipeline<br>
e.	Set the VMware_user and VMware_password to the user that will be used to download the NSX OVA and OVF tool from MyVMware <br>
6. If you did not place the files manually in the /home/concourse folder, the script will download the latest versions from MyVMware using the vmw-cli tool written by Andrew Obersnel <br>
7.	You can watch the progress of the creation of the concourse containers by running: watch docker ps
It may take a few minutes to download the files, and for all the containers to load, once it did you should see the following containers running <br><br>
![](https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/Wiki-files/Wiki%20images/continers.jpg)
<br>
* nsx-t-install <br>
* nginx <br>
* Concourse web <br>
* Concourse Worker <br>
* Postgress<br>
8. Browse to the Concourse pipeline: http://<CONCOURSE_URL>/teams/main/pipelines/install-nsx-t/ and login<br><br>

![](https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/Wiki-files/Wiki%20images/concourse1.jpg)
9. Click on the "main" team<br>
 ![](https://github.com/vmware/nsx-t-datacenter-ci-pipelines/blob/Wiki-files/Wiki%20images/concourse2.png)

<br>







