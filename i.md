# ip
link<br>
&emsp;add INTERFACE_1 type veth peer name INTERFACE_2<br>
&emsp;set INTERFACE_1<br>
netns NAMESPACE - to attach the interface to the namespace<br>
master INTERFACE<br>
up - to bring up the interface<br>
del INTERFACE - to delete the interface<br>
addr<br>
&emsp;add CIDR dev INTERFACE<br>
&emsp;-n NAMESPACE<br>
&emsp;show<br>
INTERFACE - to display the interface details<br>
type bridge - to list the interfaces with the bridge network<br>
route<br>
&emsp;add CIDR via GATEWAY - if we know the target<br>
&emsp;add default via GATEWAY - if we don’t know the target<br>
netns - to list the network namespace<br>
&emsp;add NAMESPACE<br>
&emsp;exec NAMESPACE COMMAND - to run a command within a namespace<br>
# ipconfig
Windows

# iptables
-A POSTROUTING | PREROUTING<br>
-j MASQUERADE - to replace the source IP with the actual IP<br>
-j DNAT<br>
-L - to list
-n - to display numeric output of ports<br>
-s CIDR<br>
-t nat - to create a NAT table<br>
--dport M<br>
--to-destination N<br>
# ifconfig
INTERFACE down<br>
INTERFACE up<br>
INTERFACE IP - to change the IP address of an interface.

# iwconfig
wireless configuration