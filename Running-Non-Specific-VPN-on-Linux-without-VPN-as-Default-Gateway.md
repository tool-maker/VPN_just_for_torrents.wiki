TL;DR

1) Add routing table entries pointing to the original default gateway, so that the VPN is bypassed by default.

2) Set up source address routing using commands like "ip -4/-6 rule add from ..." for the local VPN addresses.

3) Bind torrent client to the VPN interface or address.

There is more information and scripts to add and remove the needed routing table entries below.
***
These scripts provide an alternative to the approach described in "[Running OpenVPN on Linux without VPN as Default Gateway](https://github.com/tool-maker/VPN_just_for_torrents/wiki/Running-OpenVPN-on-Linux-without-VPN-as-Default-Gateway)". The scripts do not actually run OpenVPN or Wireguard. They allow you to use a custom VPN wrapper program such as Eddie from AirVPN.

These scripts adapt to Linux the approach used in "[Running OpenVPN on Windows without VPN as Default Gateway](https://github.com/tool-maker/VPN_just_for_torrents/wiki/Running-OpenVPN-on-Windows-without-VPN-as-Default-Gateway)". And many of the comments there apply here as well.

These scripts grew out of a conversation in the AirVPN forum with someone who wanted to use Eddie in Linux in a manner similar to what they had previously done in Windows.

https://airvpn.org/forums/topic/55876-split-tunnel/?do=findComment&comment=221607

That conversation may provide useful explanation.

Run ``vpn_gateway_hide`` before starting the VPN in order to prevent the VPN from becoming the default gateway.

Run ``vpn_gateway_route`` after the VPN has come up to set up source address routing.

Run ``vpn_gateway_show`` when you want to let the VPN be the default gateway for a while. When done, run ``vpn_gateway_hide`` again.

The ``vpn_gateway_squid`` script will run the SQUID HTTP proxy bound to the VPN, so that you can use it to browse (e.g. with Firefox) over the VPN without making the VPN the default gateway. Again see the discussion in the AirVPN forum.

The ``vpn_gateway_route_alias`` script extends the function of ``vpn_gateway_route``. It uses NFT to set up aliases for addresses assigned by the VPN. These alias addresses remain unchanged when you connect to a different server or switch between OpenVPN and Wireguard. You can bind a program to the alias address rather than the VPN address.

EDIT: The ``vpn_gateway_route_alias`` script to create the illusion of a fixed IP address may no longer be of much use. Instead you could look at using "pasta" to wrap the torrent program:

https://passt.top/builds/latest/web/passt.1.html

I put these scripts in the ``~/bin`` folder. "``~``" expands to the name of your "home" folder (see for example https://www.linux.com/training-tutorials/linux-directory-structure-home-and-root-folders/). The scripts go in "``~/bin``" because that directory is searched first for executable files. The file attributes for the script need to be set so that the scripts are executable.

The scripts provided below expects "sudo" (https://linux.die.net/man/8/sudo) to be set up to elevate without a password. Ubuntu did this by default the last time I used it. For Debian some additional set up is needed. Otherwise ``sudo`` the scripts so you only get prompted once.

To create an initial empty version of the ``vpn_gateway_hide`` script for example, copy the commands below and paste them into your SSH connection window:

```
mkdir -p ~/bin
touch ~/bin/vpn_gateway_hide
chmod uog+x ~/bin/vpn_gateway_hide
ls -l  ~/bin

```
There is a man page for each of the commands above at https://linux.die.net/man/1/.

The scripts are "shell" (https://man7.org/linux/man-pages/man1/bash.1.html) scripts. The scripts use the "``ip``" command (https://www.man7.org/linux/man-pages/man8/ip.8.html) to set up routing tables and routing policy rules. One script uses the "``nft``" command (https://manpages.debian.org/stable/nftables/nft.8.en.html) to set up firewall rules.

***

Run ``vpn_gateway_hide`` before starting the VPN in order to prevent the VPN from becoming the default gateway.

===> ``vpn_gateway_hide``:
```
#!/bin/sh

# helper function
token () {
N=$1
shift
eval echo \$${N}
}

echo === adding routing table entries to hide VPN ...

echo
echo === IPv4 routing table before ...
ip -4 route

echo
echo === IPv6 routing table before ...
ip -6 route

echo
echo === scanning routing table to set gateway variables ...

echo
echo === IPv4 gateway ...
# determine IPv4 gateway IP address and interface name
echo === ip -4 route show default
ip -4 route show default
ROUTE4=`ip -4 route show default`
#echo ROUTE4=$ROUTE4
GATEWAY_IP4=${ROUTE4##* via }
if [ "$GATEWAY_IP4" = "$ROUTE4" ]; then
GATEWAY_IP4=
else
GATEWAY_IP4=`token 1 $GATEWAY_IP4`
fi
echo === GATEWAY_IP4=$GATEWAY_IP4
GATEWAY_IF4=${ROUTE4##* dev }
#echo === GATEWAY_IF4=$GATEWAY_IF4
GATEWAY_IF4=`token 1 $GATEWAY_IF4`
echo === GATEWAY_IF4=$GATEWAY_IF4

echo
echo === IPv6 gateway ...
echo === ip -6 route show default
ip -6 route show default
ROUTE6=`ip -6 route show default`
#echo ROUTE6=$ROUTE6
GATEWAY_IP6=${ROUTE6##* via }
if [ "$GATEWAY_IP6" = "$ROUTE6" ]; then
GATEWAY_IP6=
else
GATEWAY_IP6=`token 1 $GATEWAY_IP6`
fi
echo === GATEWAY_IP6=$GATEWAY_IP6
GATEWAY_IF6=${ROUTE6##* dev }
#echo === GATEWAY_IF6=$GATEWAY_IF6
GATEWAY_IF6=`token 1 $GATEWAY_IF6`
echo === GATEWAY_IF6=$GATEWAY_IF6

GATEWAY_VIA4=
if [ "$GATEWAY_IP4" != "" ]; then
GATEWAY_VIA4="via $GATEWAY_IP4"
fi

GATEWAY_VIA6=
if [ "$GATEWAY_IP6" != "" ]; then
GATEWAY_VIA6="via $GATEWAY_IP6"
fi

echo
echo === adding entries to IPv4 routing table ...

# to override standard IPv4 gateway entries
sudo ip -4 route add   0.0.0.0/2 $GATEWAY_VIA4 dev $GATEWAY_IF4
sudo ip -4 route add  64.0.0.0/2 $GATEWAY_VIA4 dev $GATEWAY_IF4
sudo ip -4 route add 128.0.0.0/2 $GATEWAY_VIA4 dev $GATEWAY_IF4
sudo ip -4 route add 192.0.0.0/2 $GATEWAY_VIA4 dev $GATEWAY_IF4

echo
echo === adding entries to IPv6 routing table ...

# to override standard IPv6 Wireguard gateway entries
sudo ip -6 route add     ::/2 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 4000::/2 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 8000::/2 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add c000::/2 $GATEWAY_VIA6 dev $GATEWAY_IF6

# to override standard IPv6 OpenVPN gateway entries
sudo ip -6 route add     ::/4 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 1000::/4 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 2000::/5 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 2800::/5 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 3000::/5 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add 3800::/5 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add fc00::/8 $GATEWAY_VIA6 dev $GATEWAY_IF6
sudo ip -6 route add fd00::/8 $GATEWAY_VIA6 dev $GATEWAY_IF6

echo
echo === IPv4 routing table after ...
ip -4 route

echo
echo === IPv6 routing table after ...
ip -6 route

```

***

Run ``vpn_gateway_route`` after the VPN has come up to set up source address routing.

===> ``vpn_gateway_route``:
```
#!/bin/sh

# helper function
token () {
N=$1
shift
eval echo \$${N}
}

VPN_ROUTE_SEARCH=0.0.0.0/1  # VPN gateway
#VPN_ROUTE_SEARCH=0.0.0.0/0  # default gateway

echo
echo === scanning routing table to set VPN gateway variables ...

echo === ip -4 route show
ip -4 route show
echo === ip -6 route show
ip -6 route show

# determine VPN gateway IPv4 address and interface name
echo === ip -4 route show $VPN_ROUTE_SEARCH
ip -4 route show $VPN_ROUTE_SEARCH
ROUTE4=`ip -4 route show $VPN_ROUTE_SEARCH`
#echo ROUTE4=$ROUTE4
GATEWAY_IF=${ROUTE4##* dev }
#echo === GATEWAY_IF=$GATEWAY_IF
GATEWAY_IF=`token 1 $GATEWAY_IF`
echo === GATEWAY_IF=$GATEWAY_IF
if [ "$GATEWAY_IF" = "" ]; then
echo === ... no VPN interface found
exit
fi
GATEWAY_IP4=${ROUTE4##* via }
if [ "$GATEWAY_IP4" = "$ROUTE4" ]; then
GATEWAY_IP4=
else
GATEWAY_IP4=`token 1 $GATEWAY_IP4`
fi
echo === GATEWAY_IP4=$GATEWAY_IP4

# determine VPN gateway IPv6 address
echo === ip -6 route show dev $GATEWAY_IF
ip -6 route show dev $GATEWAY_IF
ROUTE6=`ip -6 route show dev $GATEWAY_IF`
#echo ROUTE6=$ROUTE6
GATEWAY_IP6=${ROUTE6##* via }
if [ "$GATEWAY_IP6" = "$ROUTE6" ]; then
GATEWAY_IP6=
else
GATEWAY_IP6=`token 1 $GATEWAY_IP6`
fi
echo === GATEWAY_IP6=$GATEWAY_IP6

echo
echo === scanning addresses to set VPN gateway variables ...

# determine VPN local IPv4 address
echo === ip -4 addr show dev $GATEWAY_IF
ip -4 addr show dev $GATEWAY_IF
ADDR4=`ip -4 addr show dev $GATEWAY_IF | grep global`
GATEWAY_LOCAL4=`token 2 $ADDR4`
GATEWAY_LOCAL4=${GATEWAY_LOCAL4%%/*}
echo === GATEWAY_LOCAL4=$GATEWAY_LOCAL4

# determine VPN local IPv6 address
echo === ip -6 addr show dev $GATEWAY_IF
ip -6 addr show dev $GATEWAY_IF
ADDR6=`ip -6 addr show dev $GATEWAY_IF | grep global`
GATEWAY_LOCAL6=`token 2 $ADDR6`
GATEWAY_LOCAL6=${GATEWAY_LOCAL6%%/*}
echo === GATEWAY_LOCAL6=$GATEWAY_LOCAL6

IP_TABLE=9999

GATEWAY_VIA4=
if [ "$GATEWAY_IP4" != "" ]; then
GATEWAY_VIA4="via $GATEWAY_IP4"
fi

GATEWAY_VIA6=
if [ "$GATEWAY_IP6" != "" ]; then
GATEWAY_VIA6="via $GATEWAY_IP6"
fi

echo

echo === deleting IPV4 route table $IP_TABLE ...
sudo ip -4 rule del table $IP_TABLE
sudo ip -4 route delete default table $IP_TABLE

echo === adding IPV4 default route for table $IP_TABLE ...
sudo ip -4 route add default $GATEWAY_VIA4 dev $GATEWAY_IF table $IP_TABLE

echo === adding IPV4 rule for VPN address for table $IP_TABLE ...
sudo ip -4 rule add from $GATEWAY_LOCAL4 table $IP_TABLE

echo === showing IPv4 rules for table $IP_TABLE ...
echo === ip -4 rule list table $IP_TABLE
ip -4 rule list table $IP_TABLE

echo === showing IPv4 routing table for table $IP_TABLE ...
echo === ip -4 route show table $IP_TABLE
ip -4 route show table $IP_TABLE

echo

echo === deleting IPV6 route table $IP_TABLE ...
sudo ip -6 rule del table $IP_TABLE
sudo ip -6 route delete default table $IP_TABLE

echo === adding IPV6 default route for table $IP_TABLE ...
sudo ip -6 route add default $GATEWAY_VIA6 dev $GATEWAY_IF table $IP_TABLE

echo === adding IPV6 rule for VPN address for table $IP_TABLE ...
sudo ip -6 rule add from $GATEWAY_LOCAL6 table $IP_TABLE

echo === showing IPv6 rules for table $IP_TABLE ...
echo === ip -6 rule list table $IP_TABLE
ip -6 rule list table $IP_TABLE

echo === showing IPv6 routing table for table $IP_TABLE...
echo === ip -6 route show table $IP_TABLE
ip -6 route show table $IP_TABLE

```

***

Run ``vpn_gateway_show`` when you want to let the VPN be the default gateway for a while. When done, run ``vpn_gateway_hide`` again.

===> ``vpn_gateway_show``:
```
#!/bin/sh

echo === removing routing table entries to show VPN ...

sudo ip -4 route delete   0.0.0.0/2
sudo ip -4 route delete  64.0.0.0/2
sudo ip -4 route delete 128.0.0.0/2
sudo ip -4 route delete 192.0.0.0/2

sudo ip -6 route delete     ::/2
sudo ip -6 route delete 4000::/2
sudo ip -6 route delete 8000::/2
sudo ip -6 route delete c000::/2
sudo ip -6 route delete     ::/4
sudo ip -6 route delete 1000::/4
sudo ip -6 route delete 2000::/5
sudo ip -6 route delete 2800::/5
sudo ip -6 route delete 3000::/5
sudo ip -6 route delete 3800::/5
sudo ip -6 route delete fc00::/8
sudo ip -6 route delete fd00::/8

echo
echo === IPv4 routing table after ...
ip -4 route

echo
echo === IPv6 routing table after ...
ip -6 route

```

***

The ``vpn_gateway_squid`` script will run the SQUID HTTP proxy bound to the VPN, so that you can use it to browse (e.g. with Firefox) over the VPN without making the VPN the default gateway. Again see the discussion in the AirVPN forum.

===> ``vpn_gateway_squid``:
```
#!/bin/sh

PORT=$1
if [ "$PORT" = "" ]; then PORT=3128; fi

# helper function
token () {
N=$1
shift
eval echo \$${N}
}

VPN_ROUTE_SEARCH=0.0.0.0/1  # VPN gateway
#VPN_ROUTE_SEARCH=0.0.0.0/0  # default gateway

echo
echo === scanning routing table to set VPN gateway variables ...

echo === ip -4 route show
ip -4 route show
echo === ip -6 route show
ip -6 route show

# determine VPN gateway interface name
echo === ip -4 route show $VPN_ROUTE_SEARCH
ip -4 route show $VPN_ROUTE_SEARCH
ROUTE4=`ip -4 route show $VPN_ROUTE_SEARCH`
#echo ROUTE4=$ROUTE4
GATEWAY_IF=${ROUTE4##* dev }
#echo === GATEWAY_IF=$GATEWAY_IF
GATEWAY_IF=`token 1 $GATEWAY_IF`
echo === GATEWAY_IF=$GATEWAY_IF
if [ "$GATEWAY_IF" = "" ]; then
echo === ... no VPN interface found
exit
fi

echo
echo === scanning addresses to set VPN gateway variables ...

# determine VPN local IPv4 address
echo === ip -4 addr show dev $GATEWAY_IF
ip -4 addr show dev $GATEWAY_IF
ADDR4=`ip -4 addr show dev $GATEWAY_IF | grep global`
GATEWAY_LOCAL4=`token 2 $ADDR4`
GATEWAY_LOCAL4=${GATEWAY_LOCAL4%%/*}
echo === GATEWAY_LOCAL4=$GATEWAY_LOCAL4

# determine VPN local IPv6 address
echo === ip -6 addr show dev $GATEWAY_IF
ip -6 addr show dev $GATEWAY_IF
ADDR6=`ip -6 addr show dev $GATEWAY_IF | grep global`
GATEWAY_LOCAL6=`token 2 $ADDR6`
GATEWAY_LOCAL6=${GATEWAY_LOCAL6%%/*}
echo === GATEWAY_LOCAL6=$GATEWAY_LOCAL6

NAME=squid_vpn_${PORT}

mkdir -p ~/tmp > /dev/null

cat <<EOF >~/tmp/${NAME}.conf
tcp_outgoing_address $GATEWAY_LOCAL4
tcp_outgoing_address $GATEWAY_LOCAL6
udp_outgoing_address $GATEWAY_LOCAL4
udp_outgoing_address $GATEWAY_LOCAL6
# quad9 DNS
dns_nameservers 9.9.9.9 149.112.112.112 2620:fe::fe 2620:fe::9
# Cloudflare DNS
#dns_nameservers 1.1.1.1 1.0.0.1 2606:4700:4700::1111 2606:4700:4700::1001
# Google DNS
#dns_nameservers 8.8.8.8 8.8.4.4 2001:4860:4860::8888 2001:4860:4860::8844
http_port 127.0.0.1:${PORT}
pid_filename $HOME/tmp/${NAME}.pid
acl localnet src 127.0.0.1
http_access allow localnet
shutdown_lifetime 1 seconds
buffered_logs off
access_log stdio:/dev/stdout
cache_log /dev/stdout
netdb_filename none
via off
forwarded_for delete
EOF

echo
echo === contents of squid configuration file ...

cat ~/tmp/${NAME}.conf

cd ~/tmp

SQUID_BIN=/usr/sbin/squid
echo
echo === SQUID_RUN=$SQUID_BIN

echo
echo === stopping any running squid instance ...
$SQUID_BIN -f ~/tmp/${NAME}.conf -N -k kill

echo
echo === starting squid ...
$SQUID_BIN -f ~/tmp/${NAME}.conf -N -n SQUID${PORT}

echo
echo === ... squid has stopped

```

***

The ``vpn_gateway_route_alias`` script extends the function of ``vpn_gateway_route``. It uses NFT to set up aliases for addresses assigned by the VPN. These alias addresses remain unchanged when you connect to a different server or switch between OpenVPN and Wireguard. You can bind a program to the alias address rather than the VPN address.

EDIT: This script may no longer be of much use. Instead you could look at using "pasta" to wrap the torrent program:

https://passt.top/builds/latest/web/passt.1.html

===> ``vpn_gateway_route_alias``:
```
#!/bin/sh

IP_TABLE=9998

# address aliases
ALIAS_V4=10.44.0.2
ALIAS_GW_V4=10.44.0.1
ALIAS_V6=fc00:44:0::2
ALIAS_GW_V6=fc00:44:0::1

NFT_TABLE=vpn_gateway_alias

# helper function
token () {
N=$1
shift
eval echo \$${N}
}

VPN_ROUTE_SEARCH=0.0.0.0/1  # VPN gateway
#VPN_ROUTE_SEARCH=0.0.0.0/0  # default gateway

echo
echo === scanning routing table to set VPN gateway variables ...

echo === ip -4 route show
ip -4 route show
echo === ip -6 route show
ip -6 route show

# determine VPN gateway IPv4 address and interface name
echo === ip -4 route show $VPN_ROUTE_SEARCH
ip -4 route show $VPN_ROUTE_SEARCH
ROUTE4=`ip -4 route show $VPN_ROUTE_SEARCH`
#echo ROUTE4=$ROUTE4
GATEWAY_IF=${ROUTE4##* dev }
#echo === GATEWAY_IF=$GATEWAY_IF
GATEWAY_IF=`token 1 $GATEWAY_IF`
echo === GATEWAY_IF=$GATEWAY_IF
if [ "$GATEWAY_IF" = "" ]; then
echo === ... no VPN interface found
exit
fi
GATEWAY_IP4=${ROUTE4##* via }
if [ "$GATEWAY_IP4" = "$ROUTE4" ]; then
GATEWAY_IP4=
else
GATEWAY_IP4=`token 1 $GATEWAY_IP4`
fi
echo === GATEWAY_IP4=$GATEWAY_IP4

# determine VPN gateway IPv6 address
echo === ip -6 route show dev $GATEWAY_IF
ip -6 route show dev $GATEWAY_IF
ROUTE6=`ip -6 route show dev $GATEWAY_IF`
#echo ROUTE6=$ROUTE6
GATEWAY_IP6=${ROUTE6##* via }
if [ "$GATEWAY_IP6" = "$ROUTE6" ]; then
GATEWAY_IP6=
else
GATEWAY_IP6=`token 1 $GATEWAY_IP6`
fi
echo === GATEWAY_IP6=$GATEWAY_IP6

echo
echo === scanning addresses to set VPN gateway variables ...

# determine VPN local IPv4 address
echo === ip -4 addr show dev $GATEWAY_IF
ip -4 addr show dev $GATEWAY_IF
ADDR4=`ip -4 addr show dev $GATEWAY_IF | grep global`
GATEWAY_LOCAL4=`token 2 $ADDR4`
GATEWAY_LOCAL4=${GATEWAY_LOCAL4%%/*}
echo === GATEWAY_LOCAL4=$GATEWAY_LOCAL4

# determine VPN local IPv6 address
echo === ip -6 addr show dev $GATEWAY_IF
ip -6 addr show dev $GATEWAY_IF
ADDR6=`ip -6 addr show dev $GATEWAY_IF | grep global`
GATEWAY_LOCAL6=`token 2 $ADDR6`
GATEWAY_LOCAL6=${GATEWAY_LOCAL6%%/*}
echo === GATEWAY_LOCAL6=$GATEWAY_LOCAL6

GATEWAY_VIA4=
if [ "$GATEWAY_IP4" != "" ]; then
GATEWAY_VIA4="via $GATEWAY_IP4"
fi

GATEWAY_VIA6=
if [ "$GATEWAY_IP6" != "" ]; then
GATEWAY_VIA6="via $GATEWAY_IP6"
fi

echo

echo === deleting IPV4 route table $IP_TABLE ...
sudo ip -4 rule del table $IP_TABLE
sudo ip -4 route delete default table $IP_TABLE

echo === deleting IPv4 nft table ...
sudo nft delete table ip $NFT_TABLE
#sudo nft -a list ruleset

echo === adding IPV4 default route for table $IP_TABLE ...
sudo ip -4 route add default $GATEWAY_VIA4 dev $GATEWAY_IF table $IP_TABLE

echo === adding IPv4 device address for alias ...
sudo ip -4 address add $ALIAS_V4 dev $GATEWAY_IF

echo === adding IPV4 rule for address alias for table $IP_TABLE ...
sudo ip -4 rule add from $ALIAS_V4 table $IP_TABLE

echo === showing IPv4 rules for table $IP_TABLE ...
echo === ip -4 rule list table $IP_TABLE
ip -4 rule list table $IP_TABLE

echo === showing IPv4 routing table for table $IP_TABLE ...
echo === ip -4 route show table $IP_TABLE
ip -4 route show table $IP_TABLE

echo === creating IPv4 nft table ...
sudo nft add table ip $NFT_TABLE
sudo nft flush table ip $NFT_TABLE
#sudo nft -a list ruleset

echo === setting up SNAT for IPV4 address alias ...
sudo nft create chain ip $NFT_TABLE nat_postrouting { type nat hook postrouting priority 0 \; }
sudo nft insert rule ip $NFT_TABLE nat_postrouting oifname "$GATEWAY_IF" ip saddr $ALIAS_V4 snat to $GATEWAY_LOCAL4
#sudo nft -a list table ip $NFT_TABLE

echo === setting up DNAT for IPV4 address alias ...
sudo nft create chain ip $NFT_TABLE nat_prerouting {type nat hook prerouting priority 0 \; }
sudo nft add rule ip $NFT_TABLE nat_prerouting iifname "$GATEWAY_IF" dnat to $ALIAS_V4
#sudo nft -a list table ip $NFT_TABLE

if [ "$GATEWAY_IP4" != "" ]; then

echo === adding ip route for IPV4 gateway address alias ...
sudo ip -4 route add $ALIAS_GW_V4 $GATEWAY_VIA4 dev $GATEWAY_IF table $IP_TABLE

echo === setting up DNAT for IPV4 gateway address alias ...
sudo nft create chain ip $NFT_TABLE nat_output { type nat hook output priority 0 \; }
sudo nft add rule ip $NFT_TABLE nat_output ip daddr $ALIAS_GW_V4 dnat to $GATEWAY_IP4
#sudo nft -a list table ip $NFT_TABLE

fi

echo === showing IPv4 nft rules
sudo nft -a list table ip $NFT_TABLE

echo === showing IPv4 device addresses
ip -4 address show dev $GATEWAY_IF

echo === showing IPv4 rules for table $IP_TABLE
ip -4 rule list | grep $IP_TABLE

echo === showing IPv4 routing table for table $IP_TABLE
ip -4 route show table all | grep $IP_TABLE

echo === showing IPv4 routing table for table main
ip -4 route show table main

echo

echo === deleting IPV6 route table $IP_TABLE ...
sudo ip -6 rule del table $IP_TABLE
sudo ip -6 route delete default table $IP_TABLE

echo === deleting IPv6 nft table ...
sudo nft delete table ip6 $NFT_TABLE
#sudo nft -a list ruleset

echo === adding IPV6 default route for table $IP_TABLE ...
sudo ip -6 route add default $GATEWAY_VIA6 dev $GATEWAY_IF table $IP_TABLE

echo === adding IPv6 device address for alias ...
sudo ip -6 address add $ALIAS_V6 dev $GATEWAY_IF

echo === adding IPV6 rule for address alias for table $IP_TABLE ...
sudo ip -6 rule add from $ALIAS_V6 table $IP_TABLE

echo === showing IPv6 rules for table $IP_TABLE ...
echo === ip -6 rule list table $IP_TABLE
ip -6 rule list table $IP_TABLE

echo === showing IPv6 routing table for table $IP_TABLE...
echo === ip -6 route show table $IP_TABLE
ip -6 route show table $IP_TABLE

echo === creating IPv6 nft table ...
sudo nft add table ip6 $NFT_TABLE
sudo nft flush table ip6 $NFT_TABLE
#sudo nft -a list ruleset

echo === setting up SNAT for IPV6 address alias ...
sudo nft create chain ip6 $NFT_TABLE nat_postrouting { type nat hook postrouting priority 0 \; }
sudo nft insert rule ip6 $NFT_TABLE nat_postrouting oifname "$GATEWAY_IF" ip6 saddr $ALIAS_V6 snat to $GATEWAY_LOCAL6
#sudo nft -a list table ip6 $NFT_TABLE

echo === setting up DNAT for IPV6 address alias ...
sudo nft create chain ip6 $NFT_TABLE nat_prerouting {type nat hook prerouting priority 0 \; }
sudo nft add rule ip6 $NFT_TABLE nat_prerouting iifname "$GATEWAY_IF" dnat to $ALIAS_V6
#sudo nft -a list table ip6 $NFT_TABLE

if [ "$GATEWAY_IP6" != "" ]; then

echo === adding ip route for IPV6 gateway address alias ...
sudo ip -6 route add $ALIAS_GW_V6 $GATEWAY_VIA6 dev $GATEWAY_IF

echo === setting up DNAT for IPV6 gateway address alias ...
sudo nft create chain ip6 $NFT_TABLE nat_output { type nat hook output priority 0 \; }
sudo nft add rule ip6 $NFT_TABLE nat_output ip6 daddr $ALIAS_GW_V6 dnat to $GATEWAY_IP6
#sudo nft -a list table ip6 $NFT_TABLE

fi

echo === showing IPv6 nft rules
sudo nft -a list table ip6 $NFT_TABLE
echo === showing IPv6 device addresses
ip -6 address show dev $GATEWAY_IF

echo === showing IPv6 rules for table $IP_TABLE
ip -6 rule list | grep $IP_TABLE

echo === showing IPv6 routing table for table $IP_TABLE
ip -6 route show table all | grep $IP_TABLE

echo === showing IPv6 routing table for table main
ip -6 route show table main

```
