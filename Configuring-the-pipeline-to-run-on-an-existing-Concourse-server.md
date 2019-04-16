If you are using an existing Concourse server do the following:
1. Place the NSX-T manager unified appliance OVA and the OVF tool in an accessible web server
2. Specify the web server and the file names in the param file as follows: <br>
<br>
nsx_image_webserver: "http://192.168.110.11:40001" <br>
ova_file_name: "nsx-unified-appliance-2.2.0.0.0.8680778.ova" #Uncomment this if downloaded file manually and placed under /home/concourse <br>
ovftool_file_name: "VMware-ovftool-4.2.0-5965791-lin.x86_64.bundle"<br>
<br>
3.	Register the pipeline using: fly -t (target) sp -p (pipeline name) -c (nsx-t-datacenter-ci-pipelines/pipelines/nsx-t-install.yml) -l (parameter file) <br> <br>
You can now move to the next step: <br> 
[Running the pipeline](https://github.com/vmware/nsx-t-datacenter-ci-pipelines/wiki/Running-the-pipeline)

