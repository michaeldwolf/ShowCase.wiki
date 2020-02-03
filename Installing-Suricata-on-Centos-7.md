Configuring Centos as a router

Prerequisites- 

An extra NIC will need to be added to the VM that suricata will be installed on. Do this, and restart networking on the VM using command #systemctl restart network

Configuring Firewalld to route

First, use command #nano /etc/sysctl.conf, and add line “net.ipv4.ip_forward = 1”
Then, alert sysctl to the update using command # sysctl -p

Use command #firewall-cmd --list-all to view all interfaces. There should be both interfaces listed in the public zone. One of these will need to be switched to an internal zone using command #firewall-cmd --permanent --zone=public --remove-interface=eth2, and #firewall-cmd --permanent --zone=internal --add-interface=eth2 (Be sure to use the correct interface, it might not be eth2). 

Set the proper NAT rules using commands  #firewall-cmd --direct --add-rule ipv4 nat POSTROUTING 0 -o eth1 -j MASQUERADE
#firewall-cmd --direct --add-rule ipv4 filter FORWARD 0 -i eth2 -o eth1 -j ACCEPT 
#firewall-cmd --direct --add-rule ipv4 filter FORWARD 0 -i eth1 -o eth2 -m state --state RELATED,ESTABLISHED -j ACCEPT

This will allow for proper traffic routing in and out, as well as NAT for outgoing traffic. Finish this off with #firewall-cmd --reload

Installing Suricata 

To get started, first install epel-release in order to add the necessary repositories using command
 #yum install epel-release. 
It should look something like this-
