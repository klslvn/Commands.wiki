# service
SERVICE<br>
&emsp;restart<br>
&emsp;reload<br>
&emsp;status<br>
'SERVICE1 SERVICE2'

# ss
replaces netstat

# ssh
-i IDENTITY<br>
USER@HOST<br>
## ssh-keygen
To generate key pair<br>
-b N - of N bytes<br>
-f FILE - generate FILE and FILE.pub<br>
-t rsa<br>

ssh-copy-id USER@HOST to copy the public key to the target server<br>
sshd -D - to start the ssh daemon
# shasum
FILE to generate SHA1 hash of a file<br>
-a 256 to generate SHA256 hash<br>
-a 512 to generate SHA512 hash
# shuf
-i M-N to shuffle numbers in the given range
# shutdown
N to shut down after N minutes<br>
-c to cancel the shutdown.
# sudo
COMMAND - to run as a root user
# sysctl
-w VARIABLE=VALUE - to set a variable
# sysdig
-pc<br>
-c topprocs_net / topprocs_cpu / topprocs_file<br>
container.name=CONTAINER
# systemctl
-t service to list all services and their status<br>
status SERVICE<br>
stop SERVICE<br>
start SERVICE<br>
restart SERVICE - to do hard reset<br>
reload SERVICE - to do soft reset<br>
enable SERVICE - to start service during boot<br>
list-timers