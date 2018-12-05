For details, refer to http://jensd.be/343/linux/forward-a-tcp-port-to-another-ip-or-port-using-nat-with-iptables

**Summary of steps for CentOS**

1. Enable IP forwarding
```
$ echo "net.ipv4.ip_forward = 1"|sudo tee /etc/sysctl.d/99-ipforward.conf
net.ipv4.ip_forward = 1
```

2. Activate the changes
```
$ sudo sysctl -p /etc/sysctl.d/99-ipforward.conf
```
3. Make sure iptables are running
```
$ lsmod|grep iptable
iptable_nat            12875  1 
nf_nat_ipv4            14115  1 iptable_nat
iptable_filter         12810  1 
ip_tables              27115  2 iptable_filter,iptable_nat
```
4. Add forwarding rules.

E.g. forward port 9999 on host 192.168.202.103 to port 80 on host 192.168.202.105
```
$ sudo iptables -t nat -A PREROUTING -p tcp --dport 9999 -j DNAT --to-destination 192.168.202.105:80
$ sudo iptables -t nat -A POSTROUTING -p tcp -d 192.168.202.105 --dport 80 -j SNAT --to-source 192.168.202.103
```

5. Save the rules
```
$ sudo iptables-save|sudo tee /etc/sysconfig/iptables
```