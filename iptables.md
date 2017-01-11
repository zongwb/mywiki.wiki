### Accept a subnet on a port
    $ sudo iptables -A INPUT -s 125.160.0.0/14  -p tcp --dport 5500 -j ACCEPT

#### NAT: Replace source IP
`$ sudo iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to 10.80.112.183`