Installing Suricata on Centos 7
Blake Anderson, Evan Callaghan, Michael Wolf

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
https://drive.google.com/open?id=1lLedU5u6_vAy94XvwC_guMy7XGSP-TrA
Next install suricata using command 
#yum install suricata. 
It should look something like this- 


Before suricata is started, Oinkmaster must be installed to define rules. Use command 
#wget http://prdownloads.sourceforge.net/oinkmaster/oinkmaster-2.0.tar.gz
Next, create a folder using command #mkdir /etc/oinkmaster, and unpack the tar.gz file into this folder using command 
#tar -xf oinkmaster-2.0.tar.gz -C /etc/oinkmaster/

Go into this newly made directory and you should see something like this- 

Use command #./oinkmaster.pl -C /etc/oinkmaster-2.0/oinkmaster.conf -o /etc/suricata/rules. This will import a ruleset that is included in oinkmaster into the suricata ruleset. 
Now that the rules are established, it is time to configure Suricata. We will start by enabling logging and changing a few things in the configuration file.

Logging to Graylog
Logs can be sent to Graylog for viewing using rsyslog

In /etc/suricata/suricata.yaml, find the option that enables logs to be duplicated, and change enabled to ‘yes’

While you’re there, change the host net to the appropriate IP.


In /etc/rsyslog.d, create a conf with the following 

Make sure you open up the local firewall to that port, in this case 1028, with
#firewall-cmd --add-port=1028/udp --permanent
#systemctl restart firewalld

Starting Suricata

This is the command for starting Suricata. Make sure you use the appropriate name for your interface. Ours is ens192.

You can check the logs in suricata with
#tail /var/log/suricata/fast.log


Graylog Setup

To add a new input, go to the input interface located in the system tab → input
Select syslogUDP for the input type and select new input
Choose a port that is not already used (we picked 1028)
Set the adapter address to your internet address
The input should look something like this-



Testing Suricata and logging-

We will use a bad user agent test to verify that Suricata is running and logging correctly
# apt-get install curl
# curl -A "BlackSun" www.google.com

Will report and log due to an user agent that matches known bad signatures. 
What this rule says is: "Any time Suricata sees the HTTP user-agent string "BlackSun" please alert me. User-agent strings are sometimes used by malware authors as an authentication token -- the command-and-control server will not issue commands to computers that make requests of it unless the correct user-agent string is specified by the client in the HTTP session.
![](https://drive.google.com/uc?export=view&id=1QnsyNyr1tE-cYNCbTlYBhpoF0DxBsu0g)

![](https://drive.google.com/uc?export=view&id=1MNdcmvpUxS9erxdSM_o5ovtx9b04bmQg)