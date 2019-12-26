You may not want to have a VPN as the default gateway. You may wish to use only certain programs over the VPN. In order to do this you need to suppress the VPN from becoming the default gateway and set up routing to allow "**source address routing**". Then **the client programs meant to use the VPN must be bound to the VPN interface IP address**. The client program has to provide this capabilty. Certainly torrent clients like transmission, rtorrent and deluge provide this.

A nuisance with this is that using a paid VPN service, the IP address of the VPN interface will change when you change servers. Or may even be randomly assigned each time you connect. So you have to change the client's configuration for each connection. The script below uses IPTABLES to create the illusion of a fixed IP address for the VPN interface so that you can do the client program's configuration once.

For torrenting you will want a VPN provider that forwards incoming ports. Most do not. But there are several that do this very well. Note that some VPN providers assign forwarded ports dynamically. So again you have to change the client program's configuration. You may want to avoid these.

Here is the script:

===> openvpn_exe:

```
#!/bin/bash

if [ "$script_type" != up ] || [ "$dev" == "" ]; then

# not called as openvpn "up" script

IDX=$2
if [ "$IDX" == "" ]; then IDX=1; fi
sudo openvpn \
  --config "$1" \
  --setenv CLIENT_IDX $IDX\
  --route-noexec\
  --script-security 2 \
  --up $0 \
  $OPENVPN_EXE_PARM

exit

else

# being called as openvpn "up" script

echo ===
echo entered $0
echo arguments: $*
echo working directory: `pwd`
echo ============= environment ...
env
echo .. environment =============

ALIAS_V4=10.44.${CLIENT_IDX}.2
ALIAS_V6=fc00:44:${CLIENT_IDX}::2
ALIAS_GW_V4=10.44.${CLIENT_IDX}.1
ALIAS_GW_V6=fc00:44:${CLIENT_IDX}::1

TABLE=4421${CLIENT_IDX}

if    [ "$route_vpn_gateway" != "" ] \
   && [ "$ifconfig_local"    != "" ]; then

# set up IPv4

echo ===
echo using $ALIAS_V4 as IPv4 address alias ...

echo ===
echo adding IPv4 device address ...
/sbin/ip -4 address add $ALIAS_V4 dev $dev
/sbin/ip address show dev $dev

echo ===
echo adding IPV4 rules and routes as table $TABLE ...
/sbin/ip -4 rule del table $TABLE
/sbin/ip -4 rule add from $ifconfig_local table $TABLE
/sbin/ip -4 rule add from $ALIAS_V4 table $TABLE
/sbin/ip -4 route add default via $route_vpn_gateway dev $dev table $TABLE
/sbin/ip -4 rule list
/sbin/ip -4 route list table $TABLE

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
echo using $ALIAS_GW_V4 as IPv4 gateway address alias ...

echo ===
echo adding ip route for IPV4 gateway address alias ...
/sbin/ip -4 route del $ALIAS_GW_V4
/sbin/ip -4 route add $ALIAS_GW_V4 via $route_vpn_gateway dev $dev
/sbin/ip -4 route list

echo ===
echo setting up DNAT for IPV4 gateway address alias ...
/sbin/iptables -t nat -D OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -F OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -X OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -N OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -A OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/iptables -t nat -A OUTPUT_${CLIENT_IDX} -d $ALIAS_GW_V4 -j DNAT --to-destination $route_vpn_gateway
/sbin/iptables -t nat -nvL

fi # IPv4

if    [ "$ifconfig_ipv6_remote" != "" ] \
   && [ "$ifconfig_ipv6_local"  != "" ]; then

# set up IPv6

echo ===
echo using $ALIAS_V6 as IPv6 address alias ...

echo ===
echo adding IPv6 device addresses ...
/sbin/ip -6 address add $ALIAS_V6 dev $dev
/sbin/ip address show dev $dev

echo ===
echo adding IPV6 rules and routes as table $TABLE ...
/sbin/ip -6 rule del table $TABLE
/sbin/ip -6 rule add from $ifconfig_ipv6_local table $TABLE
/sbin/ip -6 rule add from $ALIAS_V6 table $TABLE
/sbin/ip -6 route add default via fe80::8 dev $dev table $TABLE
/sbin/ip -6 rule list
/sbin/ip -6 route list table $TABLE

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
echo using $ALIAS_GW_V6 as IPv6 gateway address alias ...

echo ===
echo adding ip route for IPV6 gateway address alias ...
/sbin/ip -6 route del $ALIAS_GW_V6
/sbin/ip -6 route add $ALIAS_GW_V6 via fe80::8 dev $dev
/sbin/ip -6 route list

echo ===
echo setting up DNAT for IPV6 gateway address alias ...
/sbin/ip6tables -t nat -D OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -F OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -X OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -N OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -A OUTPUT -j OUTPUT_${CLIENT_IDX}
/sbin/ip6tables -t nat -A OUTPUT_${CLIENT_IDX} -d $ALIAS_GW_V6 -j DNAT --to-destination $ifconfig_ipv6_remote
/sbin/ip6tables -t nat -nvL

fi # IPv6

echo ===

fi # as up script

```
To try this, load the script to a folder and make it executable. Put a config file from your VPN provider there too. It should look something like this:
```
:~/tester$ ls -l
total 20
-rw-r--r-- 1 user user 9170 Nov 19 18:11 AirVPN_GB-Manchester_Orbitar_UDP-443.ovpn
-rwxr-xr-x 1 user user 5218 Dec 25 19:44 openvpn_exe
```
Then you can run the VPN like this:
```
pushd ~/tester
./openvpn_run AirVPN_GB-Manchester_Orbitar_UDP-443.ovpn

```
While it is running you can use ``curl`` in another SSH session to test this. For example:
```
ip address show
ip -4 rule show
ip -4 route show
ip -6 rule show
ip -6 route show
curl --interface 10.44.1.2 icanhazip.com
curl --interface fc00:44:1::2 icanhazip.com
curl -4 icanhazip.com
curl -6 icanhazip.com

```
The script will allow you to have more than one VPN interface at the same time. The second argument to ``openvpn_run`` is an index number, which defaults to ``1``. You can also add additional arguments to ``openvpn`` by setting the ``OPENVPN_EXE_PARM`` environment variable before calling the script.
