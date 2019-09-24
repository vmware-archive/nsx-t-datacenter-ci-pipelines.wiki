To deploy NSX-T 2.5 a few tweaks are required: <br>

In the pipeline parameter file make sure the following parameters are set: <br>
nsxt_ansible_branch: master <br>
nsx_t_pipeline_branch: nsxt_2.5.0 <br>

If using the docker image to deploy concourse, the parameter file is the nsx_config_param.yml file under /home/concourse. 

If you download the bits using the vmw-cli embedded in the docker image add in the "docker run" command add the following environment variable "-e NSXT_VERSION=2.5.0". If downloaded manually continue as usual by specifying teh file name in the parameter file as specified here:https://github.com/vmware/nsx-t-datacenter-ci-pipelines/wiki/Deploying-Concourse-using-the-Docker-Image <br> <br>

Submit your comments and have fun!
   