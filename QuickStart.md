## Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-openjre** container built as simply as possible.  

____  

### Downloading ewsdocker/debian-openjre (optional)

<ul>  

Although downloading the **ewsdocer/debian-openjre** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-openjre

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-openjre:0.1.4  

will download the **0.1.4** version of the docker _image_, and the command  
  
      docker pull ewsdocker/debian-openjre:edge  
  
will download the **edge** version to the docker _host_.  

</ul>  

____  

### Displaying the container _version_ information.
<ul>  

The following command 

    docker run --rm ewsdocker/debian-openjre:0.1.4 lms-version  

will display the image build information.  The output should look something like:

    ewsdocker/debian-openjre:0.1.4 (debian-base-gui:3.0.9, OpenJDK-8-JRE), 2018-07-14 @ 19:28:32
    ewsdocker/debian-base-gui:3.0.9 (debian-base-gui:3.0.9), 2018-07-14 @ 19:19:00
    ewsdocker/debian-base:3.0.9 (debian-9.4), 2018-07-14 @ 19:10:00
    Debian v. 9.5  

</ul>  

____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-openjre/wiki/CommandLineInterface)  
