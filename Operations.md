Updating the parameter file <br>
In case you need to modify the parameter, file or fix anything and rerun the pipeline, perform the following:
* Make your change to the parameter file <br>
* Hijack the container <br> 
  * run _**docker ps**_ to find the "nsx-t-install" container ID 
  * run _**docker exec -it <nsx-t-install-id> bash**_ <br>
  * in the container run fly-reset (this basically will run set-pipeline for the nsx-t pipeline)

