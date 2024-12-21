# kubectl
## apply
To refer to yaml<br>
-f FILE - to apply the changes in the configuration file<br>
-f DIRECTORY - to apply the changes in all the configuration files<br>
-f URL - to apply the changes in a remote configuration file<br>
-l LABEL - to apply the changes to the resources matching the label
## create
To create resources<br>
deployment<br>
&emsp;--image IMAGE - to specify the source of the deployment<br>
&emsp;NAME - to name the deployment<br>
&emsp;-- COMMAND - to run a command<br>
&emsp;--dry-run=client<br>
&emsp;-o yaml -to generate a yaml
## delete
pod POD - to delete a pod<br>
deployment DEPLOYMENT - to delete a deployment
## describe
To get information about linked resources, events<br>
deployment/DEPLOYMENT<br>
node/NODE
## expose
To create clusterIP service, by default
## run
To create pod since 1.18<br>
--image IMAGE - to specify the source of the pod<br>
NAME - to name the pod<br>
--command -- COMMAND - to run a command.
## get
To display info about a resource<br>
all - to list all the objects in the default namespace<br>
&emsp;-A - to list all the objects in all the namespace<br>
deployment - to list all the deployments<br>
events - to display all events<br>
&emsp;--watch-only #to display future events<br>
namespaces #to list all the namespaces<br>
nodes - to list all the nodes<br>
pods - to list the pods<br>
service - to list all the services<br>
-l LABEL - to filter by label<br>
-o<br>
&emsp;wide - to display additional information<br>
&emsp;yaml - to display all metadata about a resource<br>
-w - to watch the change<br>
## scale
deployment / deploy / deployments<br>
&emsp;--replicas <N> - to specify the number of replicas<br>
&emsp;DEPLOYMENT - to specify the deployment<br>

completion<br>
&emsp;SHELL - to enable auto completion, to be sourced<br>
version #to determine client and server versions