You may not want to have a VPN as the default gateway. You may wish to use only certain programs over the VPN. In order to do this you need to suppress the VPN from becoming the default gateway and set up routing to allow "**source address routing**". Then **the client programs meant to use the VPN must be bound to the VPN interface IP address**. The client program has to provide this capabilty. Torrent clients like transmission, rtorrent and deluge provide this.

A nuisance with this is that the IP address of the VPN interface will change when you change servers. Or may even be randomly assigned each time you connect. So you have to change the client's configuration for each connection. The script below uses IPTABLES to create the illusion of a fixed IP address for the VPN interface so that you can do the client program's configuration once.

For torrenting you will want a VPN provider that forwards incoming ports. Most do not. But there are several that do this very well. Note that some VPN providers assign forwarded ports dynamically. So again you have to change the client program's configuration. You may want to avoid these.

Here is a script I have in my  "``~/bin``" folder on my remote servers.

You need to make the file executable:

```
mkdir -p ~/bin
touch ~/bin/openvpn_exe
chmod uog+x ~/bin/openvpn_exe
ls -l  ~/bin

```
===> openvpn_exe:

```
nano ~/bin/openvpn_exe

```

```
#!/bin/bash

if [ "$script_type" != up ] || [ "$dev" == "" ]; then

# not called as openvpn "up" script

ALIAS_IDX=$2
#if [ "$ALIAS_IDX" == "" ]; then ALIAS_IDX=0; fi

ALIAS_IDX_SET=
if [ "$ALIAS_IDX" != "" ]; then ALIAS_IDX_SET="--setenv ALIAS_IDX $ALIAS_IDX"; fi

sudo openvpn \
  --config "$1" \
  --route-noexec \
  --script-security 2 \
  --up $0 \
  $ALIAS_IDX_SET \
  $OPENVPN_EXE_PARM

else

# being called as openvpn "up" script

echo ===
echo entered $0
echo arguments: $*
echo working directory: `pwd`
echo ============= environment ...
env
echo .. environment =============

TABLE=4421${dev#tun}

# address aliases if needed
# not used unless ALIAS_IDX is set
ALIAS_V4=10.44.${ALIAS_IDX}.2
ALIAS_GW_V4=10.44.${ALIAS_IDX}.1
ALIAS_V6=fc00:44:${ALIAS_IDX}::2
ALIAS_GW_V6=fc00:44:${ALIAS_IDX}::1

if    [ "$route_vpn_gateway" != "" ] \
   && [ "$ifconfig_local"    != "" ]; then

# set up IPv4

echo ===
echo adding IPV4 rules and routes as table $TABLE ...
/sbin/ip -4 rule del table $TABLE
/sbin/ip -4 rule del from $ifconfig_local
/sbin/ip -4 rule add from $ifconfig_local table $TABLE
/sbin/ip -4 route add default via $route_vpn_gateway dev $dev table $TABLE
/sbin/ip -4 rule list
/sbin/ip -4 route list table $TABLE

if [ "$ALIAS_IDX" != "" ]; then

# set up IPv4 address alias

echo ===
echo using $ALIAS_V4 as IPv4 address alias ...
echo using $ALIAS_GW_V4 as IPv4 gateway address alias ...

echo ===
echo adding IPv4 device address for alias ...
/sbin/ip -4 address add $ALIAS_V4 dev $dev
/sbin/ip address show dev $dev

echo ===
echo adding IPV4 route for IPV4 address alias to table $TABLE ...
/sbin/ip -4 rule del from $ALIAS_V4
/sbin/ip -4 rule add from $ALIAS_V4 table $TABLE
/sbin/ip -4 route list table $TABLE

echo ===
echo setting up SNAT for IPV4 address alias ...
/sbin/iptables -t nat -D POSTROUTING -j POSTROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -F POSTROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -X POSTROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -N POSTROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -I POSTROUTING -j POSTROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -I POSTROUTING_${ALIAS_IDX} -s $ALIAS_V4 -o $dev -j SNAT --to-source $ifconfig_local
/sbin/iptables -t nat -nvL

echo ===
echo setting up DNAT for IPV4 address alias ...
/sbin/iptables -t nat -D PREROUTING -j PREROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -F PREROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -X PREROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -N PREROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -A PREROUTING -j PREROUTING_${ALIAS_IDX}
/sbin/iptables -t nat -A PREROUTING_${ALIAS_IDX} -i $dev -j DNAT --to-destination $ALIAS_V4
/sbin/iptables -t nat -nvL

echo ===
echo adding ip route for IPV4 gateway address alias ...
/sbin/ip -4 route del $ALIAS_GW_V4
/sbin/ip -4 route add $ALIAS_GW_V4 via $route_vpn_gateway dev $dev
/sbin/ip -4 route list

echo ===
echo setting up DNAT for IPV4 gateway address alias ...
/sbin/iptables -t nat -D OUTPUT -j OUTPUT_${ALIAS_IDX}
/sbin/iptables -t nat -F OUTPUT_${ALIAS_IDX}
/sbin/iptables -t nat -X OUTPUT_${ALIAS_IDX}
/sbin/iptables -t nat -N OUTPUT_${ALIAS_IDX}
/sbin/iptables -t nat -A OUTPUT -j OUTPUT_${ALIAS_IDX}
/sbin/iptables -t nat -A OUTPUT_${ALIAS_IDX} -d $ALIAS_GW_V4 -j DNAT --to-destination $route_vpn_gateway
/sbin/iptables -t nat -nvL

fi # IPv4 address alias

fi # IPv4

if    [ "$ifconfig_ipv6_remote" != "" ] \
   && [ "$ifconfig_ipv6_local"  != "" ]; then

# set up IPv6

echo ===
echo adding IPV6 rules and routes as table $TABLE ...
/sbin/ip -6 rule del table $TABLE
/sbin/ip -6 rule del from $ifconfig_ipv6_local
/sbin/ip -6 rule add from $ifconfig_ipv6_local table $TABLE
/sbin/ip -6 route add default via fe80::8 dev $dev table $TABLE
/sbin/ip -6 rule list
/sbin/ip -6 route list table $TABLE

if [ "$ALIAS_IDX" != "" ]; then

# set up IPv6 address alias

echo ===
echo using $ALIAS_V6 as IPv6 address alias ...
echo using $ALIAS_GW_V6 as IPv6 gateway address alias ...

echo ===
echo adding IPv6 device address for alias ...
/sbin/ip -6 address add $ALIAS_V6 dev $dev
/sbin/ip address show dev $dev

echo ===
echo adding IPV6 route for address alias to table $TABLE ...
/sbin/ip -6 rule del from $ALIAS_V6
/sbin/ip -6 rule add from $ALIAS_V6 table $TABLE
/sbin/ip -6 route list table $TABLE

echo ===
echo setting up SNAT for IPV6 address alias ...
/sbin/ip6tables -t nat -D POSTROUTING -j POSTROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -F POSTROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -X POSTROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -N POSTROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -I POSTROUTING -j POSTROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -I POSTROUTING_${ALIAS_IDX} -s $ALIAS_V6 -o $dev -j SNAT --to-source $ifconfig_ipv6_local
/sbin/ip6tables -t nat -nvL

echo ===
echo setting up DNAT for IPV6 address alias ...
/sbin/ip6tables -t nat -D PREROUTING -j PREROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -F PREROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -X PREROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -N PREROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -A PREROUTING -j PREROUTING_${ALIAS_IDX}
/sbin/ip6tables -t nat -A PREROUTING_${ALIAS_IDX} -i $dev -j DNAT --to-destination $ALIAS_V6
/sbin/ip6tables -t nat -nvL

echo ===
echo adding ip route for IPV6 gateway address alias ...
/sbin/ip -6 route del $ALIAS_GW_V6
/sbin/ip -6 route add $ALIAS_GW_V6 via fe80::8 dev $dev
/sbin/ip -6 route list

echo ===
echo setting up DNAT for IPV6 gateway address alias ...
/sbin/ip6tables -t nat -D OUTPUT -j OUTPUT_${ALIAS_IDX}
/sbin/ip6tables -t nat -F OUTPUT_${ALIAS_IDX}
/sbin/ip6tables -t nat -X OUTPUT_${ALIAS_IDX}
/sbin/ip6tables -t nat -N OUTPUT_${ALIAS_IDX}
/sbin/ip6tables -t nat -A OUTPUT -j OUTPUT_${ALIAS_IDX}
/sbin/ip6tables -t nat -A OUTPUT_${ALIAS_IDX} -d $ALIAS_GW_V6 -j DNAT --to-destination $ifconfig_ipv6_remote
/sbin/ip6tables -t nat -nvL

fi # IPv6 address alias

fi # IPv6

echo ===

fi # as up script

```
The script will allow you to have more than one VPN interface at the same time, so long as two interfaces do not try to use the same IP address alias (see below).

Without the second argument to ``openvpn_exe``, no address alias is set up. Use the script without the second argument when you know what the VPN IP interface address will always be.

The second argument to ``openvpn_exe`` is an index number. This argument indicates that an address alias is wanted. The value of this index number will be used as part of the alias address. The IPv4 alias address will be ``10.44.index.2`` and the IPv6 alias address will be ``fc00:44:index::2``. Change the script if you need something else.

You can also add additional arguments to ``openvpn`` by setting the ``OPENVPN_EXE_PARM`` environment variable before calling the script.

To try this, get an OpenVPN configuration file from your VPN provider. Then you can run the VPN like this:
```
openvpn_exe some_server.ovpn 0

```
While it is running you can use ``curl`` in another SSH session to test this. For example:
```
ip address show
ip -4 rule show
ip -4 route show
ip -6 rule show
ip -6 route show

curl -4 --interface 10.44.0.2 icanhazip.com
curl -4 icanhazip.com

curl -6 --interface fc00:44:0::2 icanhazip.com
curl -6 icanhazip.com

```
So that you don't have to keep an SSH session open for it, you could run "``openvpn_exe``" in "``screen``". See "``man screen``". For example:

```
screen -fa -dmS openvpn_client openvpn_exe some_server.ovpn 0

```
To disconnect in screen is "ctrl-a" followed by "d". To resume a session is:
```
screen -r openvpn_client

```
To stop OpenVPN, resume its screen session and use "ctrl-c" to send the signal to stop.

To list sessions is
```
screen -ls

```

To start this when Linux boots, you could use "``crontab``". See "``man crontab``" and "``man 5 crontab``". You could create "``"~/bin/openvpn_client"``:
```
touch ~/bin/openvpn_client
chmod uog+x ~/bin/openvpn_client
ls -l  ~/bin

```
```
nano ~/bin/openvpn_client

```

```
#!/bin/bash

screen -fa -L -Logfile /tmp/openvpn_client_log.txt -dmS openvpn_client openvpn_exe some_server.ovpn 0

```
Then run
```
crontab -e

```
Add an entry like
```
@reboot /bin/bash -l $HOME/bin/openvpn_client

```
"``crontab -e``" will ask what editor to use. I suggest "nano".  See the bottom line in nano for how to save and exit (ctrl-o and ctrl-x).

When you want to change the VPN configuration file being used you would edit "``~/bin/openvpn_client``" to change the argument passed to "``openvpn_exe``".

The additional arguments "``-L -Logfile /tmp/openvpn_client_log.txt``" above will cause a log of the OpenVPN session to be written. You will be able to see that log using:
```
cat /tmp/openvpn_client_log.txt

```
