Note that although this page was originally written for [OpenVPN](https://openvpn.net/community/), there are scripts for using [Wireguard](https://www.wireguard.com/) instead, after the discussion of OpenVPN.

If you want to use a custom VPN wrapper program such as Eddie from AirVPN, see "[Running Non Specific VPN on Linux without VPN as Default Gateway](https://github.com/tool-maker/VPN_just_for_torrents/wiki/Running-Non-Specific-VPN-on-Linux-without-VPN-as-Default-Gateway)".
***
You may not want to have a VPN as the default gateway. You may wish to use only certain programs over the VPN. In order to do this you need to suppress the VPN from becoming the default gateway and set up routing to allow "**source address routing**". Then **the client programs meant to use the VPN must be bound to the VPN interface IP address**. The client program has to provide this capabilty.

Torrent clients like transmission, rtorrent, qbittorrent-nox and deluge provide this ability to bind to the VPN interface.

The SQUID HTTP proxy also provides this ability to bind to the VPN interface. Browsers can then use SQUID as an HTTP proxy. There is a sample script for running SQUID this way at the end of this article.

If you want to run a program that does not allow you to specify an address to bind to, or you are not sure a program is fully respecting an instruction to bind to an address, there is an "LD_PRELOAD shim" for Linux to intercept networking API calls and bind sockets to a specified source address here:

https://github.com/tool-maker/forceIP

EDIT: The shim above may no longer be the best way to go. Instead you could look at using "pasta" to wrap the program:

https://passt.top/builds/latest/web/passt.1.html

***

The basic mechanism for setting up source address routing may not be obvious from reading the script below. I will explain the basic commands needed for IPv4. You need two commands similar to this:

```
sudo ip -4 route add default via 10.4.0.1 dev tun0 table 1234
sudo ip -4 rule add from 10.4.36.17 table 1234

```
In that `tun0` was the name of the local interface for the VPN and `10.4.0.1` was the gateway IP address for the VPN. And `10.4.36.17` was the IP address of the local interface for the VPN, to which the torrent client would need to be bound. The first line adds a non-default routing table numbered as `1234`. The second line adds a routing policy rule that says that any packet coming from a socket bound to address `10.4.36.17` should use the routing table numbered `1234` rather than the normal default routing table.

***
The script provided below expects "sudo" (https://linux.die.net/man/8/sudo) to be set up to elevate without a password. Ubuntu did this by default the last time I used it. For Debian some additional set up is needed.
***

The script below uses the OpenVPN client program (https://build.openvpn.net/man/openvpn-2.5/openvpn.8.html) `--route-noexec` option to suppress the VPN from becoming the default gateway. As an alternative to running `openvpn` yourself with the `--route-noexec` option, you could maintain the real interface as the default gateway by providing routing table entries similar to those added in my Windows example. This way you could use a wrapper client from your VPN provider. You would then have to configure source address routing once the VPN was running.

A nuisance with this is that the IP address of the VPN interface will normally change when you change OpenVPN servers. Or may even be randomly assigned each time you connect. So you have to change the client's configuration for each connection. The script below uses **nftables to create the illusion of a fixed IP address** for the VPN interface so that you can do the client program's configuration once. I will leave you to read through the script for the commands needed to do that.

EDIT: The mechanism to create the illusion of a fixed IP address may no longer be of much use. Instead you could look at using "pasta" to wrap the torrent program:

https://passt.top/builds/latest/web/passt.1.html

For torrenting you will want a VPN provider that forwards incoming ports. Most do not. But there are several that do this very well. Note that some VPN providers assign forwarded ports dynamically. So again you have to change the client program's configuration. You may want to avoid these.

Here is a script I have in my  "``~/bin``" folder on my remote servers. "``~``" expands to the name of your "home" folder (see for example https://www.linux.com/training-tutorials/linux-directory-structure-home-and-root-folders/). The script is in "``~/bin``" because that directory is searched first for executable files. The file attributes for the script need to be set so that the scripts are executable.

To create an initial empty version of the script, copy the commands below and paste them into your SSH connection window:

```
mkdir -p ~/bin
touch ~/bin/openvpn_exe
chmod uog+x ~/bin/openvpn_exe
ls -l  ~/bin

```
There is a man page for each of the commands above at https://linux.die.net/man/1/.

The script is a "``bash``" (https://man7.org/linux/man-pages/man1/bash.1.html) script. The script uses the "``ip``" command (https://www.man7.org/linux/man-pages/man8/ip.8.html) to set up routing tables and routing policy rules. The script uses the "``nft``" command (https://manpages.debian.org/stable/nftables/nft.8.en.html) to set up firewall rules.

===> openvpn_exe:

To edit the ``openvpn_exe`` script using the "nano" editor, copy the command below and paste it into your SSH connection window:
```
nano ~/bin/openvpn_exe

```
Then with nano running in your SSH connection window, copy the script source below and paste it into your SSH connection window:
```
#!/bin/bash

####################################################

if [ "$script_type" == "" ] || [ "$dev" == "" ]; then

# not called as openvpn "up" or "down" script

ALIAS_IDX=$2
#if [ "$ALIAS_IDX" == "" ]; then ALIAS_IDX=0; fi

ALIAS_IDX_SET=
if [ "$ALIAS_IDX" != "" ]; then ALIAS_IDX_SET="--setenv ALIAS_IDX $ALIAS_IDX"; fi

sudo openvpn \
  --config "$1" \
  --route-noexec \
  --script-security 2 \
  --up $0 \
  --down $0 \
  $ALIAS_IDX_SET \
  $OPENVPN_EXE_PARM

####################################################

elif [ "$script_type" == up ]; then

echo === being called as openvpn "up" script
#echo === entered $0
#echo === arguments: $*
#echo === working directory: `pwd`
#echo === environment ...
#env
#echo === ... environment

PATH=/usr/sbin:/sbin:$PATH

#IP_TABLE=4421${dev#tun}
IP_TABLE=4421${ALIAS_IDX}

# address aliases if needed
# not used unless ALIAS_IDX is set
ALIAS_V4=10.44.${ALIAS_IDX}.2
ALIAS_GW_V4=10.44.${ALIAS_IDX}.1
ALIAS_V6=fc00:44:${ALIAS_IDX}::2
ALIAS_GW_V6=fc00:44:${ALIAS_IDX}::1

NFT_TABLE=openvpn_exe_${ALIAS_IDX}

# retrieve info for route to OpenVPN server
if [ "$trusted_ip" != "" ]; then
SERVER_PROTO=4
SERVER_IP=$trusted_ip
elif [ "$trusted_ip6" != "" ]; then
SERVER_PROTO=6
SERVER_IP=$trusted_ip6
fi
ROUTE=`ip -${SERVER_PROTO} route show default`
#echo ROUTE=$ROUTE
token () {
N=$1
shift
eval echo \$${N}
}
SERVER_GW=`token 3 $ROUTE`
#echo SERVER_GW=$SERVER_GW
SERVER_IF=`token 5 $ROUTE`
#echo SERVER_IF=$SERVER_IF

if    [ "$route_vpn_gateway" != "" ] \
   && [ "$ifconfig_local"    != "" ]; then

# set up IPv4

echo === adding IPV4 default route for table $IP_TABLE ...
ip -4 route add default via $route_vpn_gateway dev $dev table $IP_TABLE
if [ "$SERVER_PROTO" == "4" ]; then
echo === adding IPV4 route for server for table $IP_TABLE ...
ip -4 route add $SERVER_IP via $SERVER_GW dev $SERVER_IF table $IP_TABLE
fi
#ip -4 route show table $IP_TABLE

if [ "$ALIAS_IDX" == "" ]; then
echo === adding IPV4 rule for VPN address for table $IP_TABLE ...
#ip -4 rule del table $IP_TABLE
#ip -4 rule del from $ifconfig_local
ip -4 rule add from $ifconfig_local table $IP_TABLE
#ip -4 rule list
fi

if [ "$ALIAS_IDX" != "" ]; then

# set up IPv4 address alias

echo === using $ALIAS_V4 as IPv4 address alias ...
echo === using $ALIAS_GW_V4 as IPv4 gateway address alias ...

echo === adding IPv4 device address for alias ...
ip -4 address add $ALIAS_V4 dev $dev
#ip address show dev $dev

echo === adding IPV4 rule for address alias for table $IP_TABLE ...
#ip -4 rule del from $ALIAS_V4
ip -4 rule add from $ALIAS_V4 table $IP_TABLE
#ip -4 route show table $IP_TABLE

echo === creating IPv4 nft table ...
nft add table ip $NFT_TABLE
nft flush table ip $NFT_TABLE
#nft -a list ruleset

echo === setting up SNAT for IPV4 address alias ...
nft create chain ip $NFT_TABLE nat_postrouting { type nat hook postrouting priority 0 \; }
nft insert rule ip $NFT_TABLE nat_postrouting oifname "$dev" ip saddr $ALIAS_V4 snat to $ifconfig_local
#nft -a list table ip $NFT_TABLE

echo === setting up DNAT for IPV4 address alias ...
nft create chain ip $NFT_TABLE nat_prerouting {type nat hook prerouting priority 0 \; }
nft add rule ip $NFT_TABLE nat_prerouting iifname "$dev" dnat to $ALIAS_V4
#nft -a list table ip $NFT_TABLE

echo === adding ip route for IPV4 gateway address alias ...
#ip -4 route del $ALIAS_GW_V4
ip -4 route add $ALIAS_GW_V4 via $route_vpn_gateway dev $dev
#ip -4 route show

echo === setting up DNAT for IPV4 gateway address alias ...
nft create chain ip $NFT_TABLE nat_output { type nat hook output priority 0 \; }
nft add rule ip $NFT_TABLE nat_output ip daddr $ALIAS_GW_V4 dnat to $route_vpn_gateway
#nft -a list table ip $NFT_TABLE

echo === showing IPv4 nft rules
nft -a list table ip $NFT_TABLE

fi # IPv4 address alias

echo === showing IPv4 device addresses
ip -4 address show dev $dev

echo === showing IPv4 rules for table $IP_TABLE
ip -4 rule list | grep $IP_TABLE

echo === showing IPv4 routing table for table $IP_TABLE
ip -4 route show table all | grep $IP_TABLE

echo === showing IPv4 routing table for table main
ip -4 route show table main

fi # IPv4

if    [ "$ifconfig_ipv6_remote" != "" ] \
   && [ "$ifconfig_ipv6_local"  != "" ]; then

# set up IPv6

echo === adding IPV6 default route for table $IP_TABLE ...
ip -6 route add default via fe80::8 dev $dev table $IP_TABLE
if [ "$SERVER_PROTO" == "6" ]; then
echo === adding IPV6 route for server for table $IP_TABLE ...
ip -6 route add $SERVER_IP via $SERVER_GW dev $SERVER_IF table $IP_TABLE
fi
#ip -6 route show table $IP_TABLE

if [ "$ALIAS_IDX" == "" ]; then
echo === adding IPV6 rule for VPN address for table $IP_TABLE ...
#ip -6 rule del table $IP_TABLE
#ip -6 rule del from $ifconfig_ipv6_local
ip -6 rule add from $ifconfig_ipv6_local table $IP_TABLE
#ip -6 rule list
fi

if [ "$ALIAS_IDX" != "" ]; then

# set up IPv6 address alias

echo === using $ALIAS_V6 as IPv6 address alias ...
echo === using $ALIAS_GW_V6 as IPv6 gateway address alias ...

echo === adding IPv6 device address for alias ...
ip -6 address add $ALIAS_V6 dev $dev
#ip address show dev $dev

echo === adding IPV6 rule for address alias for table $IP_TABLE ...
#ip -6 rule del from $ALIAS_V6
ip -6 rule add from $ALIAS_V6 table $IP_TABLE
#ip -6 route show table $IP_TABLE

echo === creating IPv6 nft table ...
nft add table ip6 $NFT_TABLE
nft flush table ip6 $NFT_TABLE
#nft -a list ruleset

echo === setting up SNAT for IPV6 address alias ...
nft create chain ip6 $NFT_TABLE nat_postrouting { type nat hook postrouting priority 0 \; }
nft insert rule ip6 $NFT_TABLE nat_postrouting oifname "$dev" ip6 saddr $ALIAS_V6 snat to $ifconfig_ipv6_local
#nft -a list table ip6 $NFT_TABLE

echo === setting up DNAT for IPV6 address alias ...
nft create chain ip6 $NFT_TABLE nat_prerouting {type nat hook prerouting priority 0 \; }
nft add rule ip6 $NFT_TABLE nat_prerouting iifname "$dev" dnat to $ALIAS_V6
#nft -a list table ip6 $NFT_TABLE

echo === adding ip route for IPV6 gateway address alias ...
#ip -6 route del $ALIAS_GW_V6
ip -6 route add $ALIAS_GW_V6 via fe80::8 dev $dev
#ip -6 route show

echo === setting up DNAT for IPV6 gateway address alias ...
nft create chain ip6 $NFT_TABLE nat_output { type nat hook output priority 0 \; }
nft add rule ip6 $NFT_TABLE nat_output ip6 daddr $ALIAS_GW_V6 dnat to $ifconfig_ipv6_remote
#nft -a list table ip6 $NFT_TABLE

echo === showing IPv6 nft rules
nft -a list table ip6 $NFT_TABLE

fi # IPv6 address alias

echo === showing IPv6 device addresses
ip -6 address show dev $dev

echo === showing IPv6 rules for table $IP_TABLE
ip -6 rule list | grep $IP_TABLE

echo === showing IPv6 routing table for table $IP_TABLE
ip -6 route show table all | grep $IP_TABLE

echo === showing IPv6 routing table for table main
ip -6 route show table main

fi # IPv6

echo ===

####################################################

elif [ "$script_type" == down ]; then

echo === being called as openvpn "down" script
#echo === entered $0
#echo === arguments: $*
#echo === working directory: `pwd`
#echo === environment ...
#env
#echo === ... environment

PATH=/usr/sbin:/sbin:$PATH

#IP_TABLE=4421${dev#tun}
IP_TABLE=4421${ALIAS_IDX}

NFT_TABLE=openvpn_exe_${ALIAS_IDX}

echo === deleting IPV4 rules and routes for table $IP_TABLE ...
if [ "$trusted_ip" != "" ]; then
ip -4 route del $trusted_ip table $IP_TABLE
fi
ip -4 rule del table $IP_TABLE
#ip -4 rule list
#ip -4 route show table $IP_TABLE

echo === deleting IPV6 rules and routes for table $IP_TABLE ...
if [ "$trusted_ip6" != "" ]; then
ip -6 route del $trusted_ip6 table $IP_TABLE
fi
ip -6 rule del table $IP_TABLE
#ip -6 rule list
#ip -6 route show table $IP_TABLE

if [ "$ALIAS_IDX" != "" ]; then

echo === deleting IPv4 nft table ...
nft delete table ip $NFT_TABLE
#nft -a list ruleset

echo === deleting IPv6 nft table ...
nft delete table ip6 $NFT_TABLE
#nft -a list ruleset

fi # address alias

echo ===

####################################################

fi # as up or down script
```
To save the ``openvpn_exe`` script in nano use ``ctrl-o``. Then to exit nano use ``ctrl-x``. For a description of nano's shortcut keystrokes see https://www.nano-editor.org/dist/latest/cheatsheet.html.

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

To start this when Linux boots, you could use "``crontab``". See "``man crontab``" and "``man 5 crontab``". You could create "``~/bin/openvpn_client``":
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
***
The ``openvpn_exe`` script above adds routing control so that you can have the VPN be the default gateway if you wish. There are two scripts below for this.

If you do this on a remote server, then before you run the ``openvpn_exe_show`` script <u>you must run the ``native_if_return_on`` script</u> from the article "[Maintaining SSH Access Using a VPN on a Remote Linux Server](https://github.com/tool-maker/VPN_just_for_torrents/wiki/Maintaining-SSH-Access-Using-a-VPN-on-a-Remote-Linux-Server)". Otherwise you will lose your SSH connection and be unable to reestablish it.

When you make the VPN the default gateway, if the DNS server addresses in your "``/etc/resolv.conf``" file are not reachable via the VPN (e.g. they are internal to an ISP or VPS provider), then <u>domain name lookups will fail</u>.

To make the VPN interface the default gateway (for example "``openvpn_exe_show 0``"):
```
touch ~/bin/openvpn_exe_show
chmod uog+x ~/bin/openvpn_exe_show
ls -l  ~/bin
```
```
nano ~/bin/openvpn_exe_show
```
```
#!/bin/bash

ALIAS_IDX=$1
#if [ "$ALIAS_IDX" == "" ]; then ALIAS_IDX=0; fi

IP_TABLE=4421${ALIAS_IDX}

echo === removing any existing ip rules ...
sudo ip -4 rule del priority 1 from all
sudo ip -6 rule del priority 1 from all

echo === adding ip rules for table $IP_TABLE ...
sudo ip -4 rule add priority 1 from all table $IP_TABLE
sudo ip -6 rule add priority 1 from all table $IP_TABLE
```
To go back to the real interface as the default gateway (using "``openvpn_exe_hide``" - no alias index needed):
```
touch ~/bin/openvpn_exe_hide
chmod uog+x ~/bin/openvpn_exe_hide
ls -l  ~/bin
```
```
nano ~/bin/openvpn_exe_hide
```
```
#!/bin/bash

echo === removing any existing ip rules ...
sudo ip -4 rule del priority 1 from all
sudo ip -6 rule del priority 1 from all
```
***
Below are two scripts for using [Wireguard](https://www.wireguard.com/) in place of OpenVPN, in the same manner that OpenVPN was used above. The ``wireguard_exe_up`` script uses the ``wg`` command (https://www.man7.org/linux/man-pages/man8/wg.8.html) to set up the connection. The ``wg-quick`` command (https://man7.org/linux/man-pages/man8/wg-quick.8.html) is used only to strip extra elements from the Wireguard configuration file which ``wg`` would not understand.

To try this, get an Wireguard configuration file from your VPN provider. Then you can run the VPN like this:
```
wireguard_exe_up some_server.conf 0
```
Unlike the ``openvpn_exe`` script, this will return immediately. You do not need to open another session to test this. You can use trhe same commands that were used to test ``openvpn_exe`` above.

When you are done with the VPN connection you can stop the VPN like this:
```
wireguard_exe_down 0
```
To bring up a Wireguard connection:
```
touch ~/bin/wireguard_exe_up
chmod uog+x ~/bin/wireguard_exe_up
ls -l  ~/bin
```
```
nano ~/bin/wireguard_exe_up
```
```
#!/bin/bash

CFG_FILE=$1

ALIAS_IDX=$2

IP_TABLE=4421${ALIAS_IDX}

# address aliases if needed
# not used unless ALIAS_IDX is set
ALIAS_V4=10.44.${ALIAS_IDX}.2
ALIAS_V6=fc00:44:${ALIAS_IDX}::2

DEV=wgclient${ALIAS_IDX}

NFT_TABLE=wgclient${ALIAS_IDX}

echo === using $CFG_FILE

echo === creating wireguard device ...
sudo ip link add $DEV type wireguard

echo === setting VPN addresses for device ...
#cat $CFG_FILE | grep "^ *Address *= *"
#
ADDRESSES=`cat $CFG_FILE | grep "^ *Address *= *" | sed -e "s@ @@"  | sed -e "s@Address=@@"  | sed -e "s@,@ @"`
echo ADDRESSES=$ADDRESSES
for a in $ADDRESSES; do
  proto=4
  if echo $a | grep -q ":"; then proto=6; fi
  if [ $proto == 4 ]; then
    LOCAL_V4_PREF=$a
    LOCAL_V4=`echo $LOCAL_V4_PREF | sed -e "s@/[0-9]*@@"`
    echo === LOCAL_V4=$LOCAL_V4
    echo === adding IPv4 address $LOCAL_V4_PREF ...
    sudo ip -4 addr add $LOCAL_V4_PREF dev $DEV
  else
    LOCAL_V6_PREF=$a
    LOCAL_V6=`echo $LOCAL_V6_PREF | sed -e "s@/[0-9]*@@"`
    echo === LOCAL_V6=$LOCAL_V6
    echo === adding IPv6 address $LOCAL_V6_PREF ...
    sudo ip -6 addr add $LOCAL_V6_PREF dev $DEV
  fi
done

echo === configuring wireguard for device ...
TMP_DIR=/tmp/wireguard_exe_up
mkdir -p $TMP_DIR
TMP_CFG=$TMP_DIR/$DEV.conf
cat $CFG_FILE > $TMP_CFG
chmod o-r $TMP_CFG
wg-quick strip $TMP_CFG | sudo wg setconf $DEV /dev/stdin
rm $TMP_CFG
rmdir $TMP_DIR
#wg-quick strip $CFG_FILE | sudo wg setconf $DEV /dev/stdin
#sudo wg showconf $DEV

echo === starting device ...
sudo ip link set $DEV up

echo === showing device
ip link show dev $DEV

echo === showing device addresses
ip addr show dev $DEV

echo === showing wireguard status for device
#sudo wg showconf $DEV
sudo wg show $DEV

# retrieve info for route to Wireguard server
SERVER_IP=$(sudo wg showconf $DEV | grep "^ *Endpoint *= *" | \
             sed -e "s@ @@g"  | sed -e "s@Endpoint=@@" | sed -e "s@:[0-9]*\$@@" | sed -e "s@^\[@@" | sed -e "s@\]\$@@")
echo SERVER_IP=$SERVER_IP
SERVER_PROTO=4
if echo $SERVER_IP | grep -q ":"; then SERVER_PROTO=6; fi
echo SERVER_PROTO=$SERVER_PROTO
ROUTE=`ip -${SERVER_PROTO} route show default`
#echo ROUTE=$ROUTE
token () {
N=$1
shift
eval echo \$${N}
}
SERVER_GW=`token 3 $ROUTE`
echo SERVER_GW=$SERVER_GW
SERVER_IF=`token 5 $ROUTE`
echo SERVER_IF=$SERVER_IF

###########################################################

if [ "$LOCAL_V4" != "" ]; then

echo === adding IPV4 default route for table $IP_TABLE ...
sudo ip -4 route add default dev $DEV table $IP_TABLE
if [ "$SERVER_PROTO" == "4" ]; then
echo === adding IPV4 route for server for table $IP_TABLE ...
sudo ip -4 route add $SERVER_IP via $SERVER_GW dev $SERVER_IF table $IP_TABLE
fi
#sudo ip -4 route show table $IP_TABLE

if [ "$ALIAS_IDX" == "" ]; then
echo === adding IPV4 rule for VPN address $LOCAL_V4 for table $IP_TABLE ...
#sudo ip -4 rule del from $LOCAL_V4
sudo ip -4 rule add from $LOCAL_V4 table $IP_TABLE
#sudo ip -4 rule list
fi

if [ "$ALIAS_IDX" != "" ]; then

# set up IPv4 address alias

echo === using $ALIAS_V4 as IPv4 address alias ...

echo === adding IPv4 alias address ${ALIAS_V4} for device ...
sudo ip -4 addr add ${ALIAS_V4} dev $DEV

echo === adding IPV4 rule for address alias $ALIAS_V4 for table $IP_TABLE ...
#sudo ip -4 rule del from $ALIAS_V4
sudo ip -4 rule add from $ALIAS_V4 table $IP_TABLE
#sudo ip -4 rule list

echo === creating IPv4 nft table ...
sudo nft add table ip $NFT_TABLE
sudo nft flush table ip $NFT_TABLE
#sudo nft -a list ruleset

echo === setting up SNAT for IPV4 address alias ...
sudo nft create chain ip $NFT_TABLE nat_postrouting { type nat hook postrouting priority 0 \; }
sudo nft insert rule ip $NFT_TABLE nat_postrouting oifname "$DEV" ip saddr $ALIAS_V4 snat to $LOCAL_V4
#sudo nft -a list table ip $NFT_TABLE

echo === setting up DNAT for IPV4 address alias ...
sudo nft create chain ip $NFT_TABLE nat_prerouting {type nat hook prerouting priority 0 \; }
sudo nft add rule ip $NFT_TABLE nat_prerouting iifname "$DEV" dnat to $ALIAS_V4
#sudo nft -a list table ip $NFT_TABLE

echo === showing IPv4 nft rules
sudo nft -a list table ip $NFT_TABLE

fi # IPv4 address alias

echo === showing IPv4 rules for table $IP_TABLE
ip -4 rule list | grep $IP_TABLE

echo === showing IPv4 routing table for table $IP_TABLE
ip -4 route show table all | grep $IP_TABLE

fi # IPv4

###########################################################

if [ "$LOCAL_V6" != "" ]; then

echo === adding IPV6 default route for table $IP_TABLE ...
sudo ip -6 route add default dev $DEV table $IP_TABLE
if [ "$SERVER_PROTO" == "6" ]; then
echo === adding IPV6 route for server for table $IP_TABLE ...
sudo ip -6 route add $SERVER_IP via $SERVER_GW dev $SERVER_IF table $IP_TABLE
fi
#sudo ip -6 route show table $IP_TABLE

if [ "$ALIAS_IDX" == "" ]; then
echo === adding IPV6 rule for VPN address $LOCAL_V6 for table $IP_TABLE ...
#sudo ip -6 rule del from $LOCAL_V6
sudo ip -6 rule add from $LOCAL_V6 table $IP_TABLE
#sudo ip -6 rule list
fi

if [ "$ALIAS_IDX" != "" ]; then

# set up IPv6 address alias

echo === using $ALIAS_V6 as IPv6 address alias ...

echo === adding IPv6 alias address ${ALIAS_V6} for device ...
sudo ip -6 addr add ${ALIAS_V6} dev $DEV

echo === adding IPV6 rule for address alias $ALIAS_V6 for table $IP_TABLE ...
#sudo ip -6 rule del from $ALIAS_V6
sudo ip -6 rule add from $ALIAS_V6 table $IP_TABLE
#sudo ip -6 rule list

echo === creating IPv6 nft table ...
sudo nft add table ip6 $NFT_TABLE
sudo nft flush table ip6 $NFT_TABLE
#sudo nft -a list ruleset

echo === setting up SNAT for IPV6 address alias ...
sudo nft create chain ip6 $NFT_TABLE nat_postrouting { type nat hook postrouting priority 0 \; }
sudo nft insert rule ip6 $NFT_TABLE nat_postrouting oifname "$DEV" ip6 saddr $ALIAS_V6 snat to $LOCAL_V6
#sudo nft -a list table ip6 $NFT_TABLE

echo === setting up DNAT for IPV6 address alias ...
sudo nft create chain ip6 $NFT_TABLE nat_prerouting {type nat hook prerouting priority 0 \; }
sudo nft add rule ip6 $NFT_TABLE nat_prerouting iifname "$DEV" dnat to $ALIAS_V6
#sudo nft -a list table ip6 $NFT_TABLE

echo === showing IPv6 nft rules
sudo nft -a list table ip6 $NFT_TABLE

fi # IPv6 address alias

echo === showing IPv6 rules for table $IP_TABLE
ip -6 rule list | grep $IP_TABLE

echo === showing IPv6 routing table for table $IP_TABLE
ip -6 route show table all | grep $IP_TABLE

fi # IPv6

###########################################################

echo ===
```
To make bring down a Wireguard connection:
```
touch ~/bin/wireguard_exe_down
chmod uog+x ~/bin/wireguard_exe_down
ls -l  ~/bin
```
```
nano ~/bin/wireguard_exe_down
```
```
#!/bin/bash

ALIAS_IDX=$1

IP_TABLE=4421${ALIAS_IDX}

DEV=wgclient${ALIAS_IDX}

NFT_TABLE=wgclient${ALIAS_IDX}

if [ "$ALIAS_IDX" != "" ]; then
echo === deleting IPv4 nft table ...
sudo nft delete table ip $NFT_TABLE
#sudo nft -a list ruleset
fi

echo === removing IPv4 routes
sudo ip -4 rule del table $IP_TABLE
#ip -4 rule

if [ "$ALIAS_IDX" != "" ]; then
echo === deleting IPv6 nft table ...
sudo nft delete table ip6 $NFT_TABLE
#sudo nft -a list ruleset
fi

echo === removing IPv6 routes
sudo ip -6 rule del table $IP_TABLE
#ip -6 rule

echo === stopping and removing device
sudo ip link set $DEV down
sudo ip link del $DEV

echo ===
```
***
As mentioned above, the SQUID HTTP proxy can be bound to the VPN interface. Browsers (and other programs) can then use SQUID as an HTTP proxy. So you can browse over the VPN while the VPN is not the default gateway. What follows is a sample script to run SQUID bound to the VPN addresses used in this article. It listens on the "``localhost``" interface address (that is ``127.0.0.1``). You can specify a port number to listen on. Without this it will listen on port ``3128``. To run this on a remote server and access SQUID there from home, you would need to set up an ``ssh`` tunnel to forward the listening port. To safely allow SQUID to listen on the main interface would need additional lines in the configuration for security. I don't recommend this approach.
```
touch ~/bin/squid_vpn
chmod uog+x ~/bin/squid_vpn
ls -l  ~/bin
```
```
nano ~/bin/squid_vpn
```
```
#!/bin/bash

PORT=$1
if [ "$PORT" == "" ]; then PORT=3128; fi

NAME=squid_vpn_${PORT}

mkdir -p ~/tmp > /dev/null

cat <<EOF >~/tmp/${NAME}.conf
tcp_outgoing_address 10.44.0.2
tcp_outgoing_address fc00:44::2
udp_outgoing_address 10.44.0.2
udp_outgoing_address fc00:44::2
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

cat ~/tmp/${NAME}.conf

pushd ~/tmp > /dev/null
SQUID_BIN=/usr/sbin/squid
echo SQUID_RUN=$SQUID_BIN
$SQUID_BIN -f ~/tmp/${NAME}.conf -N -k kill
$SQUID_BIN -f ~/tmp/${NAME}.conf -N -n SQUID${PORT}
popd > /dev/null
```
