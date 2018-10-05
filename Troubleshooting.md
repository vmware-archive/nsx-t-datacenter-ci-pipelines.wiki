### NSX manager OVA auto download did not work; container exited.
Solution: it's likely the myvmware credentials were misspelled and did not work. Make sure the username is an email address, and both username and password are enclosed by single quotes (e.g. `-e VMWARE_USER='abc@efg.com' -e VMWARE_PASSWORD='pwd$pecial'`)

### There should be 3 containers related to concourse running (web, worker, postgres). But one or more are missing from `docker ps` output.
Solution: use `docker ps -a` to find the exited container(s). Then check the logs with `docker logs <container_id>`. If the error message signals the container exited due to insufficient disk space on the jumphost, clean up unused docker volumes with:  
`docker volume rm $(docker volume ls -qf dangling=true)`  
Then clean up the existing containers:
> `docker exec -it nsx-t-install bash`  
> `cd /home/concourse`  
> `docker-compose down`  
> `exit`  
> `docker stop nginx-server nsx-t-install`  
> `docker rm nginx-server nsx-t-install`   

Finally, rerun the pipeline container.

### ovftool fails to deploy NSX manager with OVA. Error from pipeline: "transfer failed; failed to send http data".
Solution: chances are the EXTERNAL_DNS environment variable passed to the container was unable to resolve vCenter's name. Rerun the docker container with a proper DNS nameserver.