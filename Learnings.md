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
![image](https://user-images.githubusercontent.com/71213629/202540430-3668707d-d239-4898-a449-8c555c494ec0.png)

>docker pull [image name] : to pull the images.

>docker run {-d/-i/-t} {--name} [container_name] [image_name]  to create container for the image
![image](https://user-images.githubusercontent.com/71213629/202543738-9cc5d036-bbcc-49cc-af65-5a0c13ae9666.png)


>docker ps :to list out container
![image](https://user-images.githubusercontent.com/71213629/202540545-0fa893b2-2601-4de0-9bdd-7eebdc6a4689.png)

>to run container in interactive way:
docker exec -it [container_name] [cmd]
 using -i 
![image](https://user-images.githubusercontent.com/71213629/202543520-4e56c014-d67b-4ff2-9dc4-386958edf7f3.png)

>docker stop [container_name /id] to stop the running command
![image](https://user-images.githubusercontent.com/71213629/202541828-d947607f-2e42-4097-95f5-ff1b862d0a74.png)


>docker logs [container_name] to check the logs of the detach mode container
![image](https://user-images.githubusercontent.com/71213629/202543738-9cc5d036-bbcc-49cc-af65-5a0c13ae9666.png)

to run container in detach mode
>docker run -d [container name] 
![image](https://user-images.githubusercontent.com/71213629/202540847-62026b20-f884-47df-92ca-33da0ad38540.png)

to check detailed information about container
>docker inspect {container_name/id}
![image](https://user-images.githubusercontent.com/71213629/202540341-7fd11d2c-abc0-41fb-bc1a-45cafb353f82.png)

to remove container 
>docker rm [Container_name]

![image](https://user-images.githubusercontent.com/71213629/202542161-ccde1d30-7f2e-478f-8993-7513cb8ab279.png)







