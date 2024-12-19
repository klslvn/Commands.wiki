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