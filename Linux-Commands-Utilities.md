#### Delete files older than 5 days in the current directory
`find /path/to/files* -maxdepth 1 -type f -mtime +5 -exec rm {} \;`

#### Check if a package is installed
`$ sudo dpkg -s libboost`

`$ sudo apt-cache show libboost`

#### Replace text in multiple files
`$ find . -name *.go -exec sed -i 's/pattern/replacement/g' {} \; `

#### OS version
`$ cat /proc/version`

`$ cat /etc/redhat-release`

`$ cat /etc/os-release`

#### Show NFS directories on remote hosts
`$ showmount -e <IP>`

#### Add a user to a group
`$ sudo usermod -a -G <group> <user>`

#### Related commands
* useradd, groupadd, groupdel, groupmod

