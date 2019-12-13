When you start a VPN on a remote Linux server your SSH connection drops, and you cannot connect to your server over SSH.

The problem is that the default gateway gets changed by the VPN, by adding routing table entries that hide the original gateway's routing table entries, and that breaks your current SSH connection unless you set up appropriate routes before you start the VPN.

***

**As a quick and dirty way** to sustain the SSH connection, add a routing table entry to direct traffic to your SSH client over the original gateway. To see the address you connected from you can do:
```
echo $SSH_CLIENT

```
To see the address and name of the current default gateway you can do:
```
ip route show default

```
and:
```
ip -6 route show default

```
Then to add the routing table entry:
```
sudo ip route add $FROM via $GW dev $DEV

```
or
```
sudo ip -6 route add $FROM via $GW dev $DEV

```
There, "``$FROM``" would be the address you connected from while "``$GW``" and "``$DEV``" would be the address and name of the original default gateway. Use either IPv4 or IPv6 syntax depending on how you connected over SSH.

SSH connections from anywhere else will still fail.

***

**For a more general purpose solution**, here are two scripts I have in my "``~/bin``" folder on my remote servers. They ensure that when a connection to the real IP interface is made, even if it is not the default gateway interface anymore, response packets for the connection go back on the real interface again. They determine the IP address and name of the original gateway interface for you. They show the IPTABLES entries that they have been installed for troubleshooting.

You need to make these files executable:

```
mkdir -p ~/bin
touch ~/bin/native_if_return_on
chmod uog+x ~/bin/native_if_return_on
touch ~/bin/native_if_return_off
chmod uog+x ~/bin/native_if_return_off
ls -l  ~/bin

```
===> native_if_return_on:

```
cat <<EOF | tee ~/bin/native_if_return_on
#!/bin/bash

echo ====== parsing for IPv4 ...

# determine address and name of gateway interface
ROUTE=`ip route show table main | grep default -`
echo ROUTE=$ROUTE
TOK=($ROUTE)
GW=${TOK[2]}
echo GW=$GW
IF=${TOK[4]}
echo IF=$IF

echo ====== setting up IPv4 for interface $IF ...

sudo iptables -t mangle -D PREROUTING -i $IF -m conntrack --ctstate NEW -j CONNMARK --set-mark 1234
# set "connection" mark of connection from eth0 when first packet of connection arrives
sudo iptables -t mangle -A PREROUTING -i $IF -m conntrack --ctstate NEW -j CONNMARK --set-mark 1234

sudo iptables -t mangle -D OUTPUT -m connmark --mark 1234 -j MARK --set-mark 4321
# set "firewall" mark for response packets in connection with our connection mark
sudo iptables -t mangle -A OUTPUT -m connmark --mark 1234 -j MARK --set-mark 4321

sudo ip route del all table 3412
# our routing table with real interface as gateway interface
sudo ip route add default via $GW dev $IF table 3412
#sudo ip route add $ROUTE table 3412

sudo ip rule del fwmark 4321
# route packets with our firewall mark using our routing table
sudo ip rule add fwmark 4321 table 3412

echo ====== listing IPv4 ...

sudo iptables -t mangle -L -v
ip rule show
ip route list table 3412

# no IPv6
#exit

echo ====== parsing for IPv6 ...

# determine address and name of gateway interface
ROUTE=`ip -6 route show table main | grep default -`
echo ROUTE=$ROUTE
TOK=($ROUTE)
GW=${TOK[2]}
echo GW=$GW
IF=${TOK[4]}
echo IF=$IF

echo ====== setting up IPv6 for interface $IF ...

sudo ip6tables -t mangle -D PREROUTING -i $IF -m conntrack --ctstate NEW -j CONNMARK --set-mark 1234
# set "connection" mark of connection from eth0 when first packet of connection arrives
sudo ip6tables -t mangle -A PREROUTING -i $IF -m conntrack --ctstate NEW -j CONNMARK --set-mark 1234

sudo ip6tables -t mangle -D OUTPUT -m connmark --mark 1234 -j MARK --set-mark 4321
# set "firewall" mark for response packets in connection with our connection mark
sudo ip6tables -t mangle -A OUTPUT -m connmark --mark 1234 -j MARK --set-mark 4321

sudo ip -6 route del all table 3412
# our routing table with real interface as gateway interface
sudo ip -6 route add default via $GW dev $IF table 3412
#sudo ip -6 route add $ROUTE table 3412

sudo ip -6 rule del fwmark 4321
# route packets with our firewall mark using our routing table
sudo ip -6 rule add fwmark 4321 table 3412

echo ====== listing IPv6 ...

sudo ip6tables -t mangle -L -v
ip -6 rule show
ip -6 route list table 3412
EOF
cat ~/bin/native_if_return_on

```

===> native_if_return_off:

```
cat <<EOF | tee ~/bin/native_if_return_off
#!/bin/bash

echo ====== parsing for IPv4 ...

# determine address and name of gateway interface
ROUTE=`ip route show table main | grep default -`
echo ROUTE=$ROUTE
TOK=($ROUTE)
IF=${TOK[4]}
echo IF=$IF

echo ====== deleting IPv4 for interface $IF ...

sudo iptables -t mangle -D PREROUTING -i $IF -m conntrack --ctstate NEW -j CONNMARK --set-mark 1234

sudo iptables -t mangle -D OUTPUT -m connmark --mark 1234 -j MARK --set-mark 4321

sudo ip route del all table 3412

sudo ip rule del fwmark 4321

echo ====== listing IPv4 ...

sudo iptables -t mangle -L -v
ip rule show
ip route list table 3412

# no IPv6
#exit

echo ====== parsing for IPv6 ...

# determine address and name of gateway interface
ROUTE=`ip -6 route show table main | grep default -`
echo ROUTE=$ROUTE
TOK=($ROUTE)
IF=${TOK[4]}
echo IF=$IF

echo ====== deleting IPv6 for interface $IF ...

sudo ip6tables -t mangle -D PREROUTING -i $IF -m conntrack --ctstate NEW -j CONNMARK --set-mark 1234

sudo ip6tables -t mangle -D OUTPUT -m connmark --mark 1234 -j MARK --set-mark 4321

sudo ip -6 route del all  table 3412

sudo ip -6 rule del fwmark 4321

echo ====== listing IPv6 ...

sudo ip6tables -t mangle -L -v
ip -6 rule show
ip -6 route list table 3412
EOF
cat ~/bin/native_if_return_off

```
