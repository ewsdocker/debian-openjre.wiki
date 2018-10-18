**Bleeding-edge Testing**  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.5.8** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

<hr>  

**ewsdocker/debian-openjre:edge**  
<ul>

**edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.8**.

    docker pull ewsdocker/debian-openjre:edge
    docker tag ewsdocker/debian-openjre:edge ewsdocker/debian-openjre:9.5.8
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-openjre-9.5.8:/root \
               --name=debian-openjre-9.5.8 \
           ewsdocker/debian-openjre:9.5.8 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-openjre:edge  

The following should work from the command-line to create and run the container:

    docker run -it \
               --rm \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-openjre-9.5.8:/workspace \
               -v ${HOME}/.config/docker/debian-openjre-9.5.8:/root \
               --name=debian-openjre-9.5.8 \
           ewsdocker/debian-openjre:9.5.8  

</ul>  
<hr>  

**ewsdocker/debian-openjre:edge-gtk3**  
<ul>

**edge-gtk3** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.8-gtk3**.

    docker pull ewsdocker/debian-openjre:edge-gtk3
    docker tag ewsdocker/debian-openjre:edge-gtk3 ewsdocker/debian-openjre:9.5.8-gtk3
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-openjre-9.5.8-gtk3:/root \
               --name=debian-openjre-9.5.8-gtk3 \
           ewsdocker/debian-openjre:9.5.8-gtk3 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-openjre:edge-gtk3  

The following should work from the command-line to create and run the container:

    docker run -it \
               --rm \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-openjre-9.5.8-gtk3:/workspace \
               -v ${HOME}/.config/docker/debian-openjre-9.5.8-gtk3:/root \
               --name=debian-openjre-9.5.8-gtk3 \
           ewsdocker/debian-openjre:9.5.8-gtk3  


</ul>  
<hr>  

**ewsdocker/debian-openjre:edge-jre-8**  
<ul>

**edge-jre-8** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.8-jre-8**.

    docker pull ewsdocker/debian-openjre:edge-jre-8
    docker tag ewsdocker/debian-openjre:edge-jre-8 ewsdocker/debian-openjre:9.5.8-jre-8
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-openjre-9.5.8-jre-8:/root \
               --name=debian-openjre-9.5.8-jre-8 \
           ewsdocker/debian-openjre:9.5.8-jre-8 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-openjre:edge-jre-8  

The following should work from the command-line to create and run the container:

    docker run -it \
               --rm \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-openjre-9.5.8-jre-8:/workspace \
               -v ${HOME}/.config/docker/debian-openjre-9.5.8-jre-8:/root \
               --name=debian-openjre-9.5.8-jre-8 \
           ewsdocker/debian-openjre:9.5.8-jre-8  

</ul>  

____  

[Command-line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-openjre/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-openjre/wiki/DockerTags)  
