# kill
-l - to list the signals<br>
-N - to send a signal to a process
# knife
To communicate with the chef server<br>
## cookbook
list - lists the cookbooks in the chef server<br>
upload COOKBOOK - uploads COOKBOOK to chef server from cookbooks directory<br>
## data
create DATA_BAG - to create a data bag in chef server<br>
&emsp;--secret-file FILE - to create an encrypted data bag<br>
from file DATA_BAG FILE - to add the file into the data bag<br>
show<br>
&emsp;DATA_BAG MEMBER - to pull information about the member<br>
&emsp;DATA_BAG/MEMBER - to pull information about the member attributes<br>
## environment
from file ENVIRONMENT.rb - to upload an environment file to the chef server<br>
list - to list the environments defined in chef server
## node
bootstrap - to bootstrap a node<br>
&emsp;FQDN<br>
&emsp;-x USER<br>
&emsp;-P PASSWORD / -i IDENTITY<br>
&emsp;--sudo<br>
&emsp;-N <NODE_NAME><br>
environment set NODE ENVIRONMENT - to assign a node to an environment<br>
run_list<br>
&emsp;add SERVER ‘RUN_LIST’ - to add a run list for the server<br>
&emsp;set SERVER ‘RUN_LIST’ - to set a run list for the mentioned node<br>
&emsp;set SERVER ‘role[ROLE]’ - to set the role as a runlist for a node<br>
show NODE_NAME - to display more information about the node<br>
&emsp;-a ATTRIBUTE - to display the attributes of a specific node<br>
&emsp;-a ATTRIBUTE.SUB_ATTRIBUTE - to display the sub attribute of a specific node<br>
## role
from file FILE - to upload a role to the chef server<br>
list - list all roles in chef server<br>
show ROLE - to see the properties of a role<br>
## ssh
SERVER / ‘role:ROLE’ - to connect to node / nodes having role as a runlist<br>
‘COMMAND’<br>
-x USER<br>
-i IDENTITY_FILE<br>

client list - returns the short name of the organization with the suffix “-validator”<br>
converge - applies the runlist mentioned in .kitchen.yml into the virtual instance<br>
create - creates the virtual instance<br>
list - to list all the virtual instances which could be used for testing<br>
login - to connect to the virtual instance<br>
ssl check - to check if your infrastructure is able to communicate with the chef server<br>
search INDEX QUERY - QUERY should be “key:value”, INDEX could be client/node/role/environment/data_bags<br>
verify - to run a test case in the virtual instance to see if it’s in the desired state<br>
winrm - to connect to a Windows node
# kubeadm
To bootstrap the cluster, requires CNI compatible network fabric<br>
init<br>
&emsp;--apiserver-advertise-address<br>
&emsp;--pod-network-cidr CIDR<br>

join<br>
&emsp;--token TOKEN<br>
&emsp;MASTER<br>

reset

upgrade<br>
&emsp;apply VERSION<br>
&emsp;node - to update other nodes in the control plane<br>
&emsp;&emsp;config<br>
&emsp;&emsp;&emsp;--kubelet-version VERSION #to update node config<br>
&emsp;plan - to do the dry run
# kube-apiserver
--basic-auth-file FILE - has a password, username, user ID, group<br>
--token-auth-file FILE - has a token, username, user ID, group<br>
--authorization-mode
# kubectl
## apply
-f FILE - to apply the changes in the configuration file<br>
-f DIRECTORY - to apply the changes in all the configuration files<br>
-f URL - to apply the changes in a remote configuration file<br>
## auth
can-i
&emsp;VERB OBJECT - to check if we have the permission<br>
--as USER - to impersonate a user
## autoscale
REPLICATION_CONTROLLER / DEPLOYMENT<br>
--min M<br>
--max N<br>
--cpu-percent N<br>
## certificate
approve CSR - to approve the CSR<br>
deny CSR - to deny the CSR
## config
current-context - to get the current context<br>
get-clusters - to list the clusters<br>
get-contexts - to list the contexts<br>
set-* - to change the context attributes<br>
set-context CONTEXT - to change the context<br>
unset<br>
&emsp;clusters<br>
&emsp;contexts<br>
use-context CONTEXT - to change the context<br>
view - to view the clusters, contexts and the current context<br>
--current - to change the current context
## create
configmap CONFIGMAP<br>
&emsp;--from-file=FILE<br>
&emsp;--from-literal=KEY=VALUE<br>
deployment<br>
&emsp;--image IMAGE - to specify the source of the deployment<br>
&emsp;NAME - to name the deployment<br>
&emsp;-- COMMAND - to run a command<br>
&emsp;--replicas <N> / --replicas=<N><br>
ingress INGRESS<br>
&emsp;--rule=”HOST/PATH=SERVICE:PORT”<br>
namespace NAMESPACE - to create a namespace<br>
secret<br>
&emsp;generic SECRET<br>
&emsp;&emsp;--from-file=FILE<br>
&emsp;&emsp;--from-literal=KEY=VALUE<br>
serviceaccount SERVICEACCOUNT<br>
token SERVICEACCOUNT<br>
clusterrole ROLE<br>
&emsp;--verb=ACTION<br>
&emsp;--resource=RESOURCE<br>
clusterrolebinding ROLE_BINDING<br>
&emsp;--clusterrole ROLE<br>
&emsp;--serviceaccount NAMESPACE:SERVICE_ACCOUNT<br>
&emsp;--user USER<br>
-f FILE
## delete
pod POD - to delete a pod<br>
deploy / deployment DEPLOYMENT - to delete a deployment<br>
persistentvolumeclaim CLAIM<br>
psp default<br>
rc REPLICATION_CONTROLLER<br>
rs / replicaset REPLICASET<br>
svc SERVICE
## describe
deployment/DEPLOYMENT<br>
jobs/JOB<br>
node/NODE<br>
ns/NAMESPACE<br>
pod/POD<br>
rc/REPLICATION_CONTROLLER
## edit
pod POD - to change the image<br>
replicaset REPLICASET
## exec
POD<br>
-c CONTAINER<br>
-it - interactive terminal<br>
-- COMMAND
## explain
RESOURCE<br>
--recursive<br>
RESOURCE.spec - to get details about all the attributes in the spec<br>
RESOURCE.spec.ATTRIBUTE - to get details about a specific attribute
## expose
To create clusterIP service, by default<br>
deploy/DEPLOYMENT<br>
--port / -p N - to expose the deployment<br>
--target-port M<br>
--name SERVICE<br>
--type<br>
&emsp;LoadBalancer - to expose as a LoadBalancer<br>
&emsp;NodePort - to expose as a NodePort<br>
pods<br>
&emsp;POD<br>
&emsp;--port N<br>
&emsp;--create-external-load-balancer
## get
all - to list all the objects in the default namespace<br>
clusterrolebinding<br>
cm / configmap / configmaps<br>
csr - to see the CSR, certificate<br>
ds / daemonset / daemonsets<br>
deploy / deployment / deployments - to list all the deployments<br>
endpoints<br>
events - to display all events<br>
&emsp;--watch-only - to display future events<br>
hpa<br>
ns / namespace / namespaces - to list all the namespaces<br>
node / nodes - to list all the nodes<br>
pod / pods - to list the pods<br>
pv / persistentvolume<br>
persistentvolumeclaim<br>
rc / replicationcontroller<br>
replicaset / rs<br>
rolebindings<br>
roles<br>
sa / serviceaccount<br>
secretproviderclass<br>
secrets<br>
statefulsets<br>
svc / service / services - to list all the services<br>
--show-labels #to show the label associated with a pod
## label
nodes<br>
&emsp;NODE<br>
&emsp;KEY=VALUE
## logs
deploy/DEPLOYMENT - to display the log of the first container in the first pod<br>
&emsp;--follow - to display future logs<br>
&emsp;--tail 1 - to display the last line in the existing file<br>
pod/POD - to display the log of the first container<br>
&emsp;-c CONTAINER - to display the log of the specified container<br>
&emsp;--all-containers=true - to display the log of all the containers<br>
-f - to stream it live
## replace
-f FILE
## rolling-update
REPLICATION_CONTROLLER / DEPLOYMENT<br>
--image IMAGE<br>
--update-period N
## rollout
history deployment/DEPLOYMENT - to get the rollout history of the deployment<br>
pause<br>
resume<br>
status deployment/DEPLOYMENT - to get the rollout status of the deployment<br>
undo deployment/DEPLOYMENT - to undo the deployment<br>
&emsp;--to-revision
## run
--image IMAGE - to specify the source of the pod<br>
NAME - to name the pod<br>
--command -- COMMAND - to run a command<br>
-mount - to specify type, source, target<br>
--restart=never - to create a static pod
## scale
deployment / deploy / deployments<br>
&emsp;DEPLOYMENT - to specify the deployment<br>
rc<br>
&emsp;REPLICATION_CONTROLLER - to specify the replica controller<br>
replicaset<br>
&emsp;REPLICASET - to specify the replica set<br>
-f FILE<br>
--current-replicas N<br>
--replicas N - to specify the number of replicas<br>
## set
image<br>
&emsp;deployment/DEPLOYMENT<br>
&emsp;CONTAINER=IMAGE:VERSION<br>
serviceaccount<br>
&emsp;deployment/DEPLOYMENT<br>
&emsp;SERVICEACCOUNT
## taint
nodes<br>
&emsp;NODE<br>
&emsp;KEY=VALUE:EFFECT - to taint a node<br>
&emsp;KEY- - to remove the taint<br>
## top
Performance metrics using metrics-server<br>
node - to view stats of nodes<br>
pod - to view stats of pods

api-resources - to list the short name, apiversion and kind of all resources in a cluster<br>
&emsp;--namespaced=true|false<br>
api-versions - to list the api versions supported by the cluster<br>
cluster-info - to get details about the cluster, master URL<br>
completion<br>
&emsp;SHELL - to enable auto completion, to be sourced<br>
cordon NODE - to make the node unschedulable<br>
diff<br>
&emsp;-f FILE - to identify the difference between the config and what’s running<br>
drain NODE - to move the pod from a node and make the node unschedulable<br>
uncordon NODE - to remove the unschedulable property of a node<br>
version #to determine client and server versions

-a / --show-all - to list completed Jobs<br>
-A / --all-namespaces - to consider all the namespace<br>
--dry-run=client<br>
--force - to force<br>
--kubeconfig FILE - to refer to a file<br>
-l / --selector LABEL - to filter by label<br>
-n / --namespace NAMESPACE<br>
--record - to record all changes, else subsequent changes are recorded<br>
--no-headers - to not print the headers<br>
-o<br>
&emsp;jsonpath=’{ JSON_PATH_QUERY }’<br>
&emsp;custom-columns=COLUMN:JSON_PATH - .items can be ignored<br>
&emsp;yaml - to generate the output in yaml<br>
&emsp;wide - to display additional columns<br>
--sort-by=COLUMN - to sort by a field, .items can be ignored<br>
--volume-driver - to use a different volume driver<br>
-w - to watch the change
# kubectx
CONTEXT - to switch the context<br>
-c to list the current context<br>
\- to switch to the previous context
# kubefed
## init
FEDERATION
--host-cluster-context=CONTEXT<br>
--dns-zone-name=DOMAIN<br>
--dns-provider=PROVIDER<br>
## join
CLUSTER<br>
--host-cluster-context=CONTEXT<br>
--secret-name=SECRET
# kubens
NAMESPACE - to switch the namespace<br>
\- to go to the previous namespace