**Command-line Interface**  

____  

**Setting the Command-line Interface**  

To do this,  

  - Download and install the **ewsdocker/debian-openjre** image:
    
      docker run --rm \
                 -v ${HOME}/bin:/userbin \
                 -v ${HOME}/.local:/usrlocal \
                 -e LMS_BASE="${HOME}/.local" \
                 -v ${HOME}/.config/docker:/conf \
                 -v ${HOME}/.config/docker/debian-openjre-9.5.2:/root \
                 --name=debian-openjre-9.5.2 \
             ewsdocker/debian-openjre:9.5.2 lms-setup  

  - If the container is not currently running, start (or restart) the <b>ewsdocker/debian-openjre</b> container  

      docker run -d \
                 -v /etc/localtime:/etc/localtime:ro \
                 -v ${HOME}/workspace-openjre-9.5.2:/workspace \
                 -v ${HOME}/.config/docker/debian-openjre-9.5.2:/root \
                 --name=debian-openjre-9.5.2 \
             ewsdocker/debian-openjre:9.5.2  

  - From the **Docker host** console (where the container was started), enter the following docker _exec_ command:  

      docker exec -it debian-openjre-9.5.2 /bin/bash  

  - When the startup has completed, a command prompt (**#**) will be presented.  
  - The default user is **root**, and the default directory will be **/root** (which may have been re-mapped to a docker **host** folder by the **docker run** command).  
  - To exit the command-line interface, type **exit** at the command prompt.  

____  
**Persisting Container Modifications**  

The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).  

____  


[Bleeding-edge Testing&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-openjre/wiki/EdgeTesting)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>&nbsp;&nbsp;Docker Tags](https://github.com/ewsdocker/debian-openjre/wiki/DockerTags)  
