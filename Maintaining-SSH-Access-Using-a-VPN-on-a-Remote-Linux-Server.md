When you start a VPN on a remote Linux server your SSH connection drops, and you cannot connect to your server over SSH.

The problem is that the default gateway gets changed by the VPN, by adding routing table entries that hide the original gateway's routing table entries, and that breaks your current SSH connection unless you set up appropriate routes before you start the VPN.

***

**<u>NOTE</u>:**

Many OpenVPN vendor's provide a client program that wraps the OpenVPN client program (https://build.openvpn.net/man/openvpn-2.5/openvpn.8.html). Often those wrappers set up firewall rules to force all traffic over the VPN, except for the traffic to the VPN server itself. For example for AirVPN this is called "network lock". This may stop any connection coming in on the real interface, even if you run my script. If you want to use such a wrapper program with the procedure described below, **<u>you must disable any such "network lock"</u>**.

For Wireguard, the obvious way to connect is using "wg-quick up ..." (https://manpages.debian.org/unstable/wireguard-tools/wg-quick.8.en.html). Although wg-quick attempts to set up a similar ﻿"network lock" effect, and there is no way to tell it not to, this procedure still works for me. Both wg-quick and my "native_if_return_on" script add a routing policy rule ("ip rule ...") with priority 0. It seems that because native_if_return_on is run before wq-quick, my priority 0 rule takes precedence.

***
The scripts provided below expect "sudo" (https://linux.die.net/man/8/sudo) to be set up to elevate without a password. Ubuntu did this by default the last time I used it. For Debian some additional set up is needed.
***

**For a general purpose solution**, here are two scripts I have in my "``~/bin``" folder on my remote servers. They ensure that when a connection to the real IP interface is made, even if it is not the default gateway interface anymore, response packets for the connection go back on the real interface again. They determine the IP address and name of the original gateway interface for you. They show the firewall and routing rules that they have installed for troubleshooting.

**<u>Note</u>** that <u>if the `native_if_return_on` script is run in an SSH session, you must exit that SSH session and come back with new one, before you start the VPN</u>. This is because the network connection of the original SSH was not subject to the `nft` rules added by `native_if_return_on`.

"``~``" expands to the name of your "home" folder (see for example https://www.linux.com/training-tutorials/linux-directory-structure-home-and-root-folders/). The scripts are in "``~/bin``" because that directory is searched first for executable files. The file attributes for the scripts need to be set so that the scripts are executable.

To create an initial empty version of the scripts, copy the commands below and paste them into your SSH connection window:

```
mkdir -p ~/bin
touch ~/bin/native_if_return_on
chmod uog+x ~/bin/native_if_return_on
touch ~/bin/native_if_return_off
chmod uog+x ~/bin/native_if_return_off
ls -l  ~/bin

```
There is a man page for each of the commands above at https://linux.die.net/man/1/.

The script is a "``bash``" (https://man7.org/linux/man-pages/man1/bash.1.html) script. The script uses the "``ip``" command (https://www.man7.org/linux/man-pages/man8/ip.8.html) to set up routing tables and routing policy rules. The script uses the "``nft``" command (https://manpages.debian.org/stable/nftables/nft.8.en.html) to set up firewall rules.

===> native_if_return_on:

To edit the ``native_if_return_on`` script using the "nano" editor, copy the command below and paste it into your SSH connection window:
```
nano ~/bin/native_if_return_on

```
Then with nano running in your SSH connection window, copy the script source below and paste it into your SSH connection window:
```
#!/bin/bash

# helper function
token () {
N=$1
shift
eval echo \$${N}
}

echo ====== parsing for IPv4 ...

# determine address and name of IPv4 gateway interface
ROUTE=`ip route show default`
echo ROUTE=$ROUTE

if [ "$ROUTE" != "" ]; then

GW=`token 3 $ROUTE`
echo GW=$GW
IF=`token 5 $ROUTE`
echo IF=$IF

echo ====== setting up IPv4 for interface $IF ...

echo ====== adding nft table ...
sudo nft add table ip native_if_return
sudo nft flush table ip native_if_return

# set "connection" mark of connection from default interface when first packet of connection arrives
echo ====== adding nft rule to set connection mark ...
sudo nft create chain ip native_if_return filter_prerouting { type filter hook prerouting priority 0 \; }
sudo nft insert rule ip native_if_return filter_prerouting iifname $IF ct state new ct mark set 1234

# set "firewall" mark for response packets in connection with our connection mark
echo ====== adding nft rule to set firewall mark ...
sudo nft create chain ip native_if_return route_output { type route hook output priority 0 \; }
sudo nft insert rule ip native_if_return route_output ct mark 1234 meta mark set 4321

#sudo ip route del all table 3412
# our routing table with real interface as gateway interface
echo ====== adding routing table ...
sudo ip route add default via $GW dev $IF table 3412
#sudo ip route add $ROUTE table 3412

#sudo ip rule del fwmark 4321
# route packets with our firewall mark using our routing table
echo ====== adding routing rule ...
sudo ip rule add priority 0 fwmark 4321 table 3412

echo ====== listing IPv4 ...

echo ====== showing nft table ...
sudo nft -a list table ip native_if_return

echo ====== showing routing rule ...
ip rule show | grep 3412

echo ====== showing routing table ...
ip route list table all | grep 3412

fi # IPv4

echo ====== parsing for IPv6 ...

# determine address and name of IPv6 gateway interface
ROUTE=`ip -6 route show default`
echo ROUTE=$ROUTE

if [ "$ROUTE" != "" ]; then

GW=`token 3 $ROUTE`
echo GW=$GW
IF=`token 5 $ROUTE`
echo IF=$IF

echo ====== setting up IPv6 for interface $IF ...

echo ====== adding nft table ...
sudo nft add table ip6 native_if_return
sudo nft flush table ip6 native_if_return

# set "connection" mark of connection from default interface when first packet of connection arrives
echo ====== adding nft rule to set connection mark ...
sudo nft create chain ip6 native_if_return filter_prerouting { type filter hook prerouting priority 0 \; }
sudo nft insert rule ip6 native_if_return filter_prerouting iifname $IF ct state new ct mark set 1234

# set "firewall" mark for response packets in connection with our connection mark
echo ====== adding nft rule to set firewall mark ...
sudo nft create chain ip6 native_if_return route_output { type route hook output priority 0 \; }
sudo nft insert rule ip6 native_if_return route_output ct mark 1234 meta mark set 4321

#sudo ip -6 route del all table 3412
# our routing table with real interface as gateway interface
echo ====== adding routing table ...
sudo ip -6 route add default via $GW dev $IF table 3412
#sudo ip -6 route add $ROUTE table 3412

#sudo ip -6 rule del fwmark 4321
# route packets with our firewall mark using our routing table
echo ====== adding routing rule ...
sudo ip -6 rule add priority 0 fwmark 4321 table 3412

echo ====== listing IPv6 ...

echo ====== showing nft table ...
sudo nft -a list table ip6 native_if_return

echo ====== showing routing rule ...
ip -6 rule show | grep 3412

echo ====== showing routing table ...
ip -6 route list table all | grep 3412

fi # IPv6

```
To save the ``native_if_return_on`` script in nano use ``ctrl-o``. Then to exit nano use ``ctrl-x``. For a description of nano's shortcut keystrokes see https://www.nano-editor.org/dist/latest/cheatsheet.html.

===> native_if_return_off:

To edit the ``native_if_return_off`` script using the "nano" editor, copy the command below and paste it into your SSH connection window:

```
nano ~/bin/native_if_return_off

```
Then with nano running in your SSH connection window, copy the script source below and paste it into your SSH connection window:
```
#!/bin/bash

echo ====== parsing for IPv4 ...

# determine address and name of IPv4 gateway interface
ROUTE=`ip route show default`
echo ROUTE=$ROUTE

if [ "$ROUTE" != "" ]; then

echo ====== deleting IPv4 ...

echo ====== deleting nft table ...
sudo nft delete table ip native_if_return

echo ====== deleting routing table ...
sudo ip route del all table 3412

echo ====== deleting routing rule ...
sudo ip rule del priority 0 fwmark 4321

fi # IPv4

echo ====== parsing for IPv6 ...

# determine address and name of IPv6 gateway interface
ROUTE=`ip -6 route show default`
echo ROUTE=$ROUTE

if [ "$ROUTE" != "" ]; then

echo ====== deleting IPv6 ...

echo ====== deleting nft table ...
sudo nft delete table ip6 native_if_return

echo ====== deleting routing table ...
sudo ip -6 route del all  table 3412

echo ====== deleting routing rule ...
sudo ip -6 rule del priority 0 fwmark 4321

fi # IPv6

```
To save the ``native_if_return_off`` script in nano use ``ctrl-o``. Then to exit nano use ``ctrl-x``. For a description of nano's shortcut keystrokes see https://www.nano-editor.org/dist/latest/cheatsheet.html.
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
