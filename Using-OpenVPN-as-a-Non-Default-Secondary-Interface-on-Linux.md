When you start a VPN on a remote Linux server your SSH connection drops, and you cannot connect to your server over SSH.

The problem is that the default gateway gets changed by the VPN, by adding routing table entries that hide the original gateway's routing table entries, and that breaks your current SSH connection. To prevent this see:

https://github.com/tool-maker/VPN_just_for_torrents/wiki/Maintaining-SSH-Access-Using-a-VPN-on-a-Remote-Linux-Server

But you may not want to have the VPN as the default gateway. You may wish to use only certain programs over the VPN, In order to do this you need to suppress the VPN from becoming the default gateay and set up routing stuff to allow "**source address routing^^". Then **the client programs meant to use the VPN must be bound to the VPN interface IP address**. The client program has to provide this capabilty. Certainly torrent clients like transmission, rtorrent and deluge provide this.

A nuisance with this is that using a paid VPN service, the IP address of the VPN interface will change when you change servers. Or may even be randomly assigned each time you connect. So you have to change the config after each connection. The sample scripts here use IPTABLES to create the illusion of a fixed IP address for the VPN interface so that you can do the client programs configuration once.

For torrenting you will want VPN provider that forwards incoming ports. Most do not. But there are several that do this very well. Note that some VPN providers assign forwarded ports dynamically. So again you have to change the client program's configuration. You may want to avoid these.

Here are the scripts:

===> openvpn_run:

```
#!/bin/bash
IDX=$2
if [ "$IDX" == "" ]; then IDX=1; fi
BASE=`dirname "$0"`
sudo openvpn \
  --config "$1" \
  --setenv CLIENT_IDX $IDX\
  --route-noexec\
  --script-security 2 \
  --up $BASE/openvpn_up
```

===> openvpn_up:

```
#!/bin/bash

echo ===
echo entered $0
echo arguments: $*
echo working directory: `pwd`
echo ============= environment ...
env
echo .. environment =============

#ALIAS_IDX=${dev#tun}
ALIAS_IDX=${CLIENT_IDX}
#echo ALIAS_IDX=$ALIAS_IDX
ALIAS_V4=10.44.${ALIAS_IDX}.2
ALIAS_V6=fc00:44:${ALIAS_IDX}::2
ALIAS_GW_V4=10.44.${ALIAS_IDX}.1
ALIAS_GW_V6=fc00:44:${ALIAS_IDX}::1

echo ===
echo using $ALIAS_V4 as IPv4 address alias ...
echo using $ALIAS_V6 as IPv6 address alias ...

echo ===
echo adding device addresses ...
/sbin/ip -4 address add $ALIAS_V4 dev $dev
/sbin/ip -6 address add $ALIAS_V6 dev $dev
/sbin/ip address show dev $dev

HASH=$((16#`echo $CLIENT_IDX | md5sum | while read a b; do echo $a; done`))
TABLE=${HASH:1:5}

echo ===
echo adding IPV4 rules and routes as table $TABLE ...
/sbin/ip -4 rule del table $TABLE
/sbin/ip -4 rule add from $ifconfig_local table $TABLE
/sbin/ip -4 rule add from $ALIAS_V4 table $TABLE
/sbin/ip -4 route add default via $route_vpn_gateway dev $dev table $TABLE
/sbin/ip -4 rule list
/sbin/ip -4 route list table $TABLE

if [ "$ifconfig_ipv6_local" != "" ]; then
echo ===
echo adding IPV6 rules and routes as table $TABLE ...
/sbin/ip -6 rule del table $TABLE
/sbin/ip -6 rule add from $ifconfig_ipv6_local table $TABLE
/sbin/ip -6 rule add from $ALIAS_V6 table $TABLE
/sbin/ip -6 route add default via fe80::8 dev $dev table $TABLE
/sbin/ip -6 rule list
/sbin/ip -6 route list table $TABLE
fi

echo ===
echo setting up SNAT for IPV4 address alias ...
/sbin/iptables -t nat -D POSTROUTING -j POSTROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -F POSTROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -X POSTROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -N POSTROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -I POSTROUTING -j POSTROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -I POSTROUTING_${CLIENT_IDX} -s $ALIAS_V4 -o $dev -j SNAT --to-source $ifconfig_local
/sbin/iptables -t nat -nvL

echo ===
echo setting up DNAT for IPV4 address alias ...
/sbin/iptables -t nat -D PREROUTING -j PREROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -F PREROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -X PREROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -N PREROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -A PREROUTING -j PREROUTING_${CLIENT_IDX}
/sbin/iptables -t nat -A PREROUTING_${CLIENT_IDX} -i $dev -j DNAT --to-destination $ALIAS_V4
/sbin/iptables -t nat -nvL

echo ===
echo setting up SNAT for IPV6 address alias ...
/sbin/ip6tables -t nat -D POSTROUTING -j POSTROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -F POSTROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -X POSTROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -N POSTROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -I POSTROUTING -j POSTROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -I POSTROUTING_${CLIENT_IDX} -s $ALIAS_V6 -o $dev -j SNAT --to-source $ifconfig_ipv6_local
/sbin/ip6tables -t nat -nvL

echo ===
echo setting up DNAT for IPV6 address alias ...
/sbin/ip6tables -t nat -D PREROUTING -j PREROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -F PREROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -X PREROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -N PREROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -A PREROUTING -j PREROUTING_${CLIENT_IDX}
/sbin/ip6tables -t nat -A PREROUTING_${CLIENT_IDX} -i $dev -j DNAT --to-destination $ALIAS_V6
/sbin/ip6tables -t nat -nvL

echo ===
echo using $ALIAS_GW_V4 as IPv4 gateway address alias ...
echo using $ALIAS_GW_V6 as IPv6 gateway address alias ...

echo ===
echo adding ip route for IPV4 gateway address alias ...
/sbin/ip -4 route del $ALIAS_GW_V4
/sbin/ip -4 route add $ALIAS_GW_V4 via $route_vpn_gateway dev $dev
/sbin/ip -4 route list

echo ===
echo adding ip route for IPV6 gateway address alias ...
/sbin/ip -6 route del $ALIAS_GW_V6
/sbin/ip -6 route add $ALIAS_GW_V6 via fe80::8 dev $dev
/sbin/ip -6 route list

echo ===
echo setting up DNAT for IPV4 gateway address alias ...
/sbin/iptables -t nat -D OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -F OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -X OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -N OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -A OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -A OUTPUT_${CLIENT_IDX} -d $ALIAS_GW_V4 -j DNAT --to-destination $route_vpn_gateway
/sbin/iptables -t nat -nvL

echo ===
echo setting up DNAT for IPV6 gateway address alias ...
/sbin/ip6tables -t nat -D OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -F OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -X OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -N OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -A OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -A OUTPUT_${CLIENT_IDX} -d $ALIAS_GW_V6 -j DNAT --to-destination $ifconfig_ipv6_remote
/sbin/ip6tables -t nat -nvL

echo ===
```
To try these, load these two scripts to a folder. Put a config file from you VPN provider there too. It should look something like this:
```
:~/tester$ ls -l
total 24
-rw-r--r-- 1 user user 9170 Nov 19 18:11 AirVPN_GB-Manchester_Orbitar_UDP-443.ovpn
-rwxr-xr-x 1 user user  202 Dec 24 17:14 openvpn_run
-rwxr-xr-x 1 user user 4736 Dec 24 16:52 openvpn_up
```
Then you can run the VPN like this:
```
pushd ~/tester
./openvpn_run AirVPN_GB-Manchester_Orbitar_UDP-443.ovpn
```
While it is running you can use ``curl`` in another SSH session to test this. For example:
```
ip address show
ip route show
curl --interface 10.44.1.2 icanhazip.com
curl --interface fc00:44:1::2 icanhazip.com
curl -4 icanhazip.com
curl -6 icanhazip.com
```
