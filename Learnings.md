# Here we share useful blog links or some youtube videos related to the topics.

Youtube video on filesystem implementation.
[file system implementation](https://www.youtube.com/watch?v=n2AAhiujAqs&ab_channel=drdelhart)
---

16/11/22:
#About Docker:
So docker is kind of software is like platform where u can put ur application or software and u can test it.
Docker is client side application prog and it design container for u!
Act as service and can deployed
it act as social networking platforms like facebook insta etc. so u can share/post container images.
It consist of Container.

## What is Container??
It is kind of environment where u can run ur applications and all dependencies that need to run an application like OS,networks configration & it consist of the s/f packages that is need to run an any application.
It basically virtualize everything which is need to run s/f.

### What is Container images?
Docker Container Images is lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.

Container images become containers at runtime and in the case of Docker containers – images become containers when they run on Docker Engine.

What is Docker Engine??
it is container runtime that runs on Various linux and Windows Server OS.
It Creates tooling and a universal packaging approach that bundles up all the application dependencies inside a container which is then run on Docker Engine.
Docker Engine enables containerized applications to run anywhere consistently on any infrastructure, solving “dependency hell” for developers and operations teams, and eliminating the “it works on my laptop!” problem.  

commands in docker
>docker images : it will show the pull / downloaded images which are at the public /private repos
>docker pull [image name] : to pull the images.
>docker run {-d/-i/-t} {--name} [container_name] [image_name]  to create container for the image
>docker ps :to list out container
>to run container in interactive way:
docker exec -it [container_name] [cmd] 
>docker stop [container_name /id] to stop the running command
>docker logs [container_name] to check the logs of the detach mode container
to run container in detach mode
>docker run -d [container name] 

to check detailed information about container
>docker inspect {container_name/id}
![image](https://user-images.githubusercontent.com/71213629/202540203-75bb7528-76b7-474c-985b-6fe0fc0400e8.png)








