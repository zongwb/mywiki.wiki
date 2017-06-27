#### Accept a subnet on a port
`$ sudo iptables -A INPUT -s 125.160.0.0/14  -p tcp --dport 5500 -j ACCEPT`

#### Accept ping
`$ sudo iptables -A INPUT -i eth0 -p icmp --icmp-type 8 -m limit --limit 10/s --limit-burst 10 -j ACCEPT`

#### Add default gateway
`$ sudo ip route add default dev eth0` 
  _**or**_  
`$ sudo ip route add default via 10.80.112.254`

#### Add a route
`$ sudo ip route add 138.198.230.0/24 dev eth0`

#### NAT: Replace source IP
`$ sudo iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to 10.80.112.183`

`$ sudo iptables -t nat -A POSTROUTING -j SNAT --to-source 192.168.1.100-192.168.1.200`

#### Route from one interface to another
`$ sudo iptables -A FORWARD -i br0 -o eth0 -j ACCEPT`

`$ sudo iptables -I FORWARD -i br0 -s 10.80.117.13 --sport 1000:1010 -m iprange --dst-range 138.198.230.170-138.198.230.172 -o eth0 -j ACCEPT`

#### Maintain established connections while restarting
`$ sudo iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT`
