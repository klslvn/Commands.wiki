### ansible
Syntax - ansible HOST -m MODULE -a COMMAND<br>
HOST - all / GROUP <br>
MODULE - ping, copy, apt, user, setup.<br>
-b to run as root user.<br>
--list-hosts to list the hosts in the inventory file.<br>
--tree DIRECTORY gather facts in a file named IP in the DIRECTORY.<br>
-e / --extra-vars "VARIABLE=VALUE" to declare variable
-i INVENTORY
-m MODULE
### ansible-playbook
-b - become<br>
-i INVENTORY<br>
FILE<br>
--key-file FILE<br>
-u USER<br>

# apachectl
configtest - to check for errors

### apk
alpine package manager

# apt
## apt-cache
madison PACKAGE - version and the source
## apt-get
install PACKAGE<br>
upgrade - to update installed packages<br>
dist-upgrade - to upgrade the entire system
# aws
## s3
cp FILE s3://BUCKET/FILE