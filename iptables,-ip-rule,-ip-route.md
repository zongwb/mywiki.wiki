#### Accept a subnet on a port
`$ sudo iptables -A INPUT -s 125.160.0.0/14  -p tcp --dport 5500 -j ACCEPT`

#### NAT: Replace source IP
`$ sudo iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to 10.80.112.183`

#### Route from one interface to another
`$ sudo iptables -A FORWARD -i br0 -o eth0 -j ACCEPT`

#### Add default gateway
`$ sudo ip route add default dev eth0` 
  _**or**_  
`$ sudo ip route add default via 10.80.112.254`


