Updating the parameter file <br>
In case you need to modify the parameter, file or fix anything and rerun the pipeline, perform the following:
* Make your change to the parameter file <br>
* Hijack the container <br> 
  * run _**docker ps**_ to find the "nsx-t-install" container ID 
  * run _**docker exec -it <nsx-t-install-id> bash**_ <br>
  * in the container run fly-reset (this basically will run set-pipeline for the nsx-t pipeline) 
<br>
<br>
Cleaning up <br>

If you want to re-run from scratch do the following to cleanup: <br>
* Stop containers - docker stop $(docker ps -a -q) <br>
* Delete images -  docker rmi -f $(docker images -a -q) <br>
* clear cache - docker system prune --all <br>
* unregister the vCenter extension - https://docs.vmware.com/en/VMware-NSX-T/2.2/com.vmware.nsxt.admin.doc/GUID-E6E2F017-1106-48C5-ABCA-3D3E9130A863.html 
