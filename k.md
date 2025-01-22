# kill
-l - to list the signals<br>
-N - to send a signal to a process
# knife
To communicate with the chef server<br>
converge - applies the runlist mentioned in .kitchen.yml into the virtual instance<br>
create - creates the virtual instance<br>
list - to list all the virtual instances which could be used for testing<br>
login - to connect to the virtual instance<br>
# kubeadm
To bootstrap the cluster<br>
init<br>
&emsp;--apiserver-advertise-address<br>
&emsp;--pod-network-cidr CIDR<br>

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
## certificate
approve CSR - to approve the CSR<br>
deny CSR - to deny the CSR
## config
current-context - to get the current context<br>
get-clusters - to list the clusters<br>
get-contexts - to list the contexts<br>
set-* - to change the context attributes<br>
set-context CONTEXT - to change the context<br>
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
deployment DEPLOYMENT - to delete a deployment<br>
persistentvolumeclaim CLAIM<br>
replicaset REPLICASET
## describe
deployment/DEPLOYMENT<br>
node/NODE<br>
pod/POD
## edit
pod POD - to change the image<br>
replicaset REPLICASET
## exec
-it - interactive terminal<br>
CONTAINER<br>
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
&emsp;NodePort - to expose as a NodePort
## get
all - to list all the objects in the default namespace<br>
clusterrolebinding<br>
cm / configmap / configmaps<br>
csr - to see the CSR, certificate<br>
daemonset / daemonsets<br>
deploy / deployment / deployments - to list all the deployments<br>
events - to display all events<br>
&emsp;--watch-only - to display future events<br>
ns / namespace / namespaces - to list all the namespaces<br>
node / nodes - to list all the nodes<br>
pod / pods - to list the pods<br>
persistentvolume<br>
persistentvolumeclaim<br>
replicationcontroller<br>
replicaset / rs<br>
rolebindings<br>
roles<br>
sa / serviceaccount<br>
secretproviderclass<br>
secrets<br>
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
## rollout
history deployment/DEPLOYMENT - to get the rollout history of the deployment<br>
status deployment/DEPLOYMENT - to get the rollout status of the deployment<br>
undo deployment/DEPLOYMENT - to undo the deployment
## run
--image IMAGE - to specify the source of the pod<br>
NAME - to name the pod<br>
--command -- COMMAND - to run a command<br>
-mount - to specify type, source, target<br>
--restart=never - to create a static pod
## scale
deployment / deploy / deployments<br>
&emsp;DEPLOYMENT - to specify the deployment<br>
replicaset<br>
&emsp;REPLICASET - to specify the replica set<br>
-f FILE<br>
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
cluster-info - to get details about the cluster<br>
completion<br>
&emsp;SHELL - to enable auto completion, to be sourced<br>
cordon NODE - to make the node unschedulable<br>
diff<br>
&emsp;-f FILE - to identify the difference between the config and what’s running<br>
drain NODE - to move the pod from a node and make the node unschedulable<br>
uncordon NODE - to remove the unschedulable property of a node<br>
version #to determine client and server versions

-A / --all-namespaces - to consider all the namespace<br>
--dry-run=client<br>
--force - to force<br>
--kubeconfig FILE - to refer to a file<br>
-l / --selector LABEL - to filter by label<br>
-n / --namespace NAMESPACE<br>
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
# kubens
NAMESPACE - to switch the namespace<br>
\- to go to the previous namespace