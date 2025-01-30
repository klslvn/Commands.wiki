### date

### dnf
install PACKAGE<br>
clean all - to remove the cache.
# docker
## app<br>
install APPLICATION<br>
&emsp;--target-context CONTEXT<br>
ls - to list the apps
## cluster<br>
create<br>
&emsp;--file FILE<br>
&emsp;--name CLUSTER<br>
inspect CLUSTER - to inspect the clusters<br>
ls - to list the clusters
## compose
up - to create a bridge network
## container<br>
exec<br>
&emsp;-it - to connect to an existing container<br>
inspect CONTAINER_ID - to view the metadata about the container<br>
&emsp;--format “{{ .NetworkSettings.IPAddress }}” - to get the IP address<br>
logs CONTAINER_ID - to view the logs of a container<br>
&emsp;-f - to follow the logs<br>
ls - to list the running containers<br>
&emsp;-a - to list all the containers<br>
port CONTAINER_ID - to view the exposed ports in a container<br>
rm CONTAINER_ID - to remove a stopped container<br>
&emsp;-f - to remove a running container<br>
run - starts a new container<br>
&emsp;--detach / -d - detached<br>
&emsp;--env / -e VARIABLE=VALUE - to pass an environment variable<br>
&emsp;--health-cmd=”COMMAND” - to do a health check<br>
&emsp;-i / --interactive - to start a container interactively<br>
&emsp;IMAGE:VERSION<br>
&emsp;--name CONTAINER - to give a name<br>
&emsp;--network NETWORK - to attach a container to a network<br>
&emsp;--network-alias DNS_NAME - to provide a DNS name<br>
&emsp;--publish / -p HOST_PORT:CONTAINER_PORT - port mapping<br>
&emsp;--restart unless-stopped - restart as part of the host reboot<br>
&emsp;--rm - to remove the container, if stopped<br>
&emsp;-t / --tty - to open a pseudo terminal<br>
&emsp;-v /BIND_MOUNT:DIRECTORY - to create and refer to a bind mount<br>
&emsp;-v VOLUME:DIRECTORY - to create and refer to a named volume<br>
stats - to view live performance data of all containers<br>
stop CONATINER_ID - to stop the container<br>
top CONTAINER_ID - to view the process in a container
## context<br>
create CONTEXT<br>
&emsp;--docker “host=ssh://HOST” - defined in ~/.ssh/config<br>
&emsp;--docker “host=tcp://HOST:PORT”<br>
use CONTEXT - to switch the default context
## docker-compose<br>
build - to rebuild<br>
config - to create a config file merging instructions in multiple files<br>
down - to stop containers, networks, volumes<br>
&emsp;--rmi all - to remove all images<br>
&emsp;--rmi local - to remove locally built images<br>
&emsp;-v - to delete the volume<br>
restart SERVICE - to restart only a specific service<br>
stop - to stop components started<br>
up - to start containers, networks, volumes<br>
-f FILE - to refer to a file. If multiple files are specified 1st file will be applied first
## docker-machine<br>
create NODE - to create a node with busybox OS<br>
&emsp;--driver<br>
env<br>
&emsp;default - to print the default environment variables used by docker<br>
&emsp;NODE - to display the environment variable of the node<br>
ssh NODE - to login to the node<br>
upgrade NODE - to upgrade the version of docker machine
## exec
Creates an additional process
## image<br>
build<br>
&emsp;-f / --file FILE - to build an image from the file<br>
&emsp;-t TAG - to apply a tag<br>
&emsp;. - to build from the Dockerfile in current directory<br>
history IMAGE - to see the layers of the image<br>
inspect IMAGE - to view the metadata about an image<br>
ls - to list the images in the local image cache<br>
prune - to remove dangling images<br>
&emsp;-a - to remove unused images<br>
push IMAGE:TAG - to push an image to the default registry<br>
&emsp;HOST/IMAGE - to push an image to a custom registry<br>
tag IMAGE:TAG IMAGE_NEW:TAG_NEW - to add a new tag an image
## network<br>
connect - to connect a container to a network<br>
create - to create a network<br>
&emsp;--driver overlay - to create a multi host network<br>
disconnect - to disconnect a container from a network<br>
inspect NETWORK - to view metadata about the network<br>
ls - to list the network
## node<br>
ls - to list the manager, worker<br>
ps - to list the processes in the current node<br>
&emsp;NODE - to list the process in the mentioned node<br>
update<br>
&emsp;--availability drain NODE - to add a manager to the swarm<br>
&emsp;--label-add KEY=VALUE - to add a label to be used in a constraint<br>
&emsp;--role manager NODE - to promote the node as a manager
## run<br>
-d - detached<br>
-p HOST_PORT:CONTAINER_PORT - port mapping<br>
IMAGE
## secret<br>
create SECRET<br>
&emsp;FILE - to create a secret from a file<br>
&emsp;- to create a secret from a piped echo<br>
ls - to list the secrets
## service<br>
create<br>
&emsp;IMAGE COMMAND<br>
&emsp;--mount type=mount,source=X,target=TARGET<br>
&emsp;--name SERVICE<br>
&emsp;--network NETWORK<br>
&emsp;-p HOST_PORT:CONTAINER_PORT<br>
&emsp;--replicas N<br>
&emsp;--secret SECRET - to refer to a secret<br>
ls - to list the services<br>
ps SERVICE - to list the process in a service<br>
rm SERVICE - to remove the service<br>
rollback SERVICE - to rollback to the previous version<br>
scale SERVICE=N - to control the number of replicas<br>
update<br>
&emsp;SERVICE<br>
&emsp;--force - to rebalance<br>
&emsp;--image IMAGE<br>
&emsp;--replicas N - to scale up / down the number of replicas<br>
&emsp;--secret-rm - to remove the secret
## stack<br>
deploy<br>
ls - to list the stacks<br>
ps STACK - to list the status of a stack<br>
services STACK - to display output of all services of a stack<br>
-c FILE STACK - to create a stack based on the config file
## swarm<br>
init - root signing cert created, cert issued to manager, join tokens created, raft database created to store root CA<br>
&emsp;--advertise-addr IP - to initialize a manager<br>
&emsp;--force-new-cluster - to regain quorum<br>
join<br>
&emsp;--token TOKEN - to add a worker<br>
join-token manager - to join the node as a manager<br>
## system<br>
df - to display disk size of images, containers, volumes, build cache<br>
prune - to delete stopped containers, unused networks / build cache
## volume<br>
create - to use custom drivers and labels<br>
inspect VOLUME - to view metadata about the volume<br>
ls - to list the volumes<br>
prune - to delete unused volumes

changelog - to refer to docker-changelog in ~/.docker/cli-plugins directory<br>
cp FILE CONTAINER:DIRECTORY<br>
exec - needs a command as it creates an additional process<br>
images - to list images<br>
info - to check if swarm is active, to list the configuration values, to check where docker stores its file<br>
login SERVER - to login to registry, defaults to DockerHub<br>
logout - to logout as credentials are stored locally<br>
logs -f CONTAINER<br>
ps - to see the running process<br>
pull IMAGE - to pull an image from the registry<br>
rm CONTAINER<br>
start CONTAINER <br>
stop CONTAINER<br>
version - to see if the client can connect to the server<br>

--constraint - hard preference<br>
--context / -c CONTEXT - to use a context<br>
--detach - defaults to false<br>
--filter FILTER<br>
--network=host - will not use virtual network<br>
--network=none - to remove eth0 and use localhost<br>
--placement-pref - soft preference<br>
-v - to refer to volume, will not work in service