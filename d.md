### date

### dnf
install PACKAGE<br>
clean all - to remove the cache.
# docker
version - to see if the client can connect to the server<br>
run - starts a new container<br>
&emsp;-d - detached<br>
&emsp;-p HOST_PORT:CONTAINER_PORT - port mapping<br>
&emsp;IMAGE
ps - to see the running process<br>
info - to check if swarm is active<br>
container<br>
&emsp;run - starts a new container<br>
&emsp;&emsp;--publish / -p HOST_PORT:CONTAINER_PORT - port mapping<br>
&emsp;&emsp;--detach / -d - detached<br>
&emsp;&emsp;--name CONTAINER - to give a name<br>
&emsp;&emsp;-i / --interactive - to start a container interactively<br>
&emsp;&emsp;-t / --tty - to open a pseudo terminal<br>
&emsp;&emsp;--env / -e VARIABLE=VALUE - to pass an environment variable<br>
&emsp;&emsp;--network NETWORK - to attach a container to a network<br>
&emsp;&emsp;--rm - to remove the container, if stopped<br>
&emsp;&emsp;-v VOLUME:DIRECTORY - to create and refer to a named volume<br>
&emsp;&emsp;-v /BIND_MOUNT:DIRECTORY - to create and refer to a bind mount<br>
&emsp;&emsp;IMAGE:VERSION<br>
&emsp;&emsp;--health-cmd=”COMMAND” - to do a health check<br>
&emsp;&emsp;--restart unless-stopped - restart as part of the host reboot<br>
&emsp;&emsp;--network-alias DNS_NAME - to provide a DNS name<br>
&emsp;ls - to list the running containers<br>
&emsp;&emsp;-a - to list all the containers<br>
&emsp;stop CONATINER_ID - to stop the container<br>
&emsp;logs CONTAINER_ID - to view the logs of a container<br>
&emsp;&emsp;-f - to follow the logs<br>
&emsp;top CONTAINER_ID - to view the process in a container<br>
&emsp;rm CONTAINER - to remove a stopped container<br>
&emsp;&emsp;-f - to remove a running container<br>
&emsp;inspect CONTAINER_ID - to view the metadata about the container<br>
&emsp;&emsp;--format “{{ .NetworkSettings.IPAddress }}” - to get the IP address<br>
&emsp;stats - to view live performance data of all containers<br>
&emsp;exec<br>
&emsp;&emsp;-it - to connect to an existing container<br>
&emsp;port CONTAINER_ID - to view the exposed ports in a container<br>
pull IMAGE - to pull an image from the registry<br>
image<br>
&emsp;ls - to list the images in the local image cache<br>
&emsp;history IMAGE - to see the layers of the image<br>
&emsp;inspect IMAGE - to view the metadata about an image<br>
&emsp;tag IMAGE:TAG IMAGE_NEW:TAG_NEW - to add a new tag an image<br>
&emsp;push IMAGE:TAG - to push an image to the registry<br>
&emsp;&emsp;HOST/IMAGE - to push an image to a custom registry<br>
&emsp;build
&emsp;&emsp;-f FILE / --file FILE - to build an image from the file<br>
&emsp;&emsp;-t TAG - to apply a tag<br>
&emsp;&emsp;. - to build from the Dockerfile in current directory<br>
&emsp;prune - to remove dangling images<br>
&emsp;&emsp;-a - to remove unused images<br>
network<br>
&emsp;ls - to list the network<br>
&emsp;inspect NETWORK - to view metadata about the network<br>
&emsp;create - to create a network<br>
&emsp;&emsp;--driver overlay - to create a multi host network<br>
&emsp;connect - to connect a container to a network<br>
&emsp;disconnect - to disconnect a container from a network<br>
login SERVER - to login to registry, defaults to DockerHub<br>
logout - to logout as credentials are stored locally<br>
system<br>
&emsp;prune - to delete stopped containers, unused networks / build cache<br>
&emsp;df - to display disk size of images, containers, volumes, build cache<br>
volume<br>
&emsp;prune - to delete unused volumes<br>
&emsp;ls - to list the volumes<br>
&emsp;inspect VOLUME - to view metadata about the volume<br>
&emsp;create - to use custom drivers and labels<br>
swarm<br>
&emsp;init - root signing cert created, cert issued to manager, join tokens created, raft database created to store root CA<br>
&emsp;&emsp;--advertise-addr IP - to initialize a manager<br>
&emsp;&emsp;--force-new-cluster - to regain quorum<br>
&emsp;join<br>
&emsp;&emsp;--token TOKEN - to add a worker<br>
&emsp;join-token manager - to join the node as a manager<br>

start - starts a stopped container<br>
exec - needs a command as it creates an additional process<br>
--network=host - will not use virtual network<br>
--network=none - to remove eth0 and use localhost<br>
compose<br>
&emsp;up<br>
--detach - defaults to false<br>
-v - to refer to volume, will not work in service<br>
--constraint - hard preference<br>
--placement-pref - soft preference