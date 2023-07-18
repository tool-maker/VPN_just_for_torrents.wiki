Note that although this page was originally written for [OpenVPN](https://openvpn.net/community/), the techniques described also work with [Wireguard](https://www.wireguard.com/).
***
TL;DR

1) Add routing table entries pointing to the original default gateway, so that the VPN is bypassed by default.

2) Bind qBittorrent (or other torrent client) to the VPN interface (or address). A Windows process bound to a network interface will ignore routing table entries that are not for that interface. So qBittorrent will use the VPN.

3) Optionally use Windows firewall to block any traffic from qBittorrent originating from the real network interface.

There is more information and ".bat" scripts to add and remove the needed routing table entries below.
***
There is a more explanatory (but dated) guide about this here:

https://github.com/tool-maker/VPN_just_for_torrents/wiki/Guide-to-Setting-Up-VPN-Just-for-Torrenting-on-Windows
***
There is an adaptation of this approach for Linux described here:

https://github.com/tool-maker/VPN_just_for_torrents/wiki/Running-Non-Specific-VPN-on-Linux-without-VPN-as-Default-Gateway
***

You may not want to have a VPN as the default gateway. You may wish to use only certain programs over the VPN. In order to do this you need to suppress the VPN from becoming the default gateway and set up routing to allow "**source address routing**". **<u>Below there is a script to set this up</u>** (``VPN_gateway_hide.bat``), and another to remove this again (``VPN_gateway_show.bat``).

Then **<u>the client programs meant to use the VPN must be bound to the VPN interface IP address</u>**. The client program has to provide this capabilty.

Torrent clients like uTorrent, qBittorrent, transmission, deluge and Vuze provide an option to have them bind to the VPN interface.

NOTE:

The ``VPN_gateway_hide.bat`` script determines what the default gateway addresses for IPv4 and IPv6 are. If you feel this makes it too complicated, <u>you could instead use your own script with commands for hard-coded gateway addresses</u>. However the IPv6 one may keep changing unless you switch to "stateful"/DHCP for IPv6 address assignment in your router, rather than "stateless".

***

**<u>NOTE</u>:**

Many OpenVPN vendor's provide a client program that wraps the OpenVPN client program (https://openvpn.net/community-downloads/). Often those wrappers set up firewall rules to force all traffic over the VPN, except for the traffic to the VPN server itself. For example for AirVPN this is called "network lock". If you want to use such an OpenVPN wrapper program with the procedure described below, **<u>you must disable any such "network lock"</u>**.

You can use the Wireguard Windows client program (https://www.wireguard.com/install/) with this procedure. But you must edit the tunnel and ensure that "Block untunneled traffic (kill-switch)" **<u>is not checked</u>**. Otherwise the Wireguard Windows client will set up a similar ﻿"network lock" effect.

Another concern is that you may encounter issues with DNS servers. I would suggest that you **<u>do not let the VPN client alter your DNS settings</u>**. With the OpenVPN command-line client you can add the command line option "`--pull-filter ignore dhcp-option`". Or with OpenVPN GUI use "Edit Config" and add "`pull-filter ignore dhcp-option`" as the first line. With the Wireguard client edit the tunnel and remove any line like "`DNS = ...`".

If you find that DNS fails when you do use the VPN, then you can set your DNS servers in Windows to use Cloudflare:

https://developers.cloudflare.com/1.1.1.1/setup-1.1.1.1/windows

Cloudflare DNS will be reachable with either your real interface or the VPN. So would Google DNS. Another choice would be Quad9:

https://www.quad9.net/

***

The script ``VPN_gateway_hide.bat`` below works because of <u>the way Windows handles source address routing</u>. If the program is bound to a source IP address, that IP address is used as the source IP address for connections sourced from that socket and the adapter associated with that source IP is used as the source interface. <u>The route table is searched but **only for routes that can be reached from that source interface**</u>. There is some discussion of this here:

https://learn.microsoft.com/en-us/previous-versions/technet-magazine/cc137807(v=msdn.10)

When OpenVPN starts, it will attempt to override the default gateway by adding routing table entries that will mask the original default gateway. ``VPN_gateway_hide.bat`` adds routing table entries that mask the entries added by OpenVPN. So the default gateway remains in effect. <u>When a program is bound to the VPN IP address, the routing table entries added by ``VPN_gateway_hide.bat`` will be ignored, and the VPN will be used</u>. The routing table entries added by ``VPN_gateway_hide.bat`` are temporary, and will be gone after a Windows restart.

<u>For torrenting you will want a VPN provider that forwards incoming ports</u>. Most do not. But there are several that do this very well. Note that some VPN providers assign forwarded ports dynamically. So you have to change the client program's configuration repeatedly. You may want to avoid these.

Windows will consider the OpenVPN network interface to be a "public" network. So <u>for port forwarding to work, your torrent client needs Windows Firewall permission to receive connections on a "public" network</u>. A simple way to do this is to remove the existing firewall entries for the program. Then when the program is restarted you will be prompted again asking whether to allow connections from "private" and "public" networks. To start Windows Firewall:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "WF.msc"

If you are using uTorrent, uTorrent (older releases at least) will ignore your instruction to bind the VPN and use the default gateway if the address you specify does no﻿t exist.

<u>It is possible to block uTorrent or another torrent client from using the real gateway with Windows Firewall</u>. See the longer guide linked to above. The method is to block out-going traffic for that program from IP ranges ``192.168.0.0/16`` (for IPv4) and ``2000::/3`` (for IPv6). This presumes that your router uses NAT for IPv4 (with the usual LAN private address range) but not for IPv6. Add the rules in "Outbound Rules". One for IPv4 and one for IPv6. The address goes in the "Scope" tab in "Local IP address". Check "Block the connection" in the "General" tab. The program path goes in the "Programs and Services" tab in "This program".

When using OpenVPN, <u>the IP address of the VPN interface will typically change when you change OpenVPN servers</u>. Hopefully it will not change when you reconnect to the same server. When it changes you have to change the client's configuration. <u>Unless the client allows you to specify the VPN interface name</u> rather than the VPN IP address. The name of the VPN interface will not change. <u>qBittorrent does allow you to use the VPN interface name</u> rather than the VPN IP address.

When using Wireguard, the IP address of the VPN interface will typically be the same for each server. But the name of the interface will change.

After you start the VPN, in order to see what the VPN interface IP address and interface name are you can:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "cmd"
- in the command window enter "ipconfig /all"

Some folks find the "[ForceBindIP](https://r1ch.net/projects/forcebindip)" program helpful for dealing with clients that do not accept the VPN interface name instead of the address. ForceBindIP identifies an IP interface by its "GUID". And the page in the previous link says to look in the registry to determine this. As an alternative way you can:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "cmd"
- in the command window enter "services.msc" to start the "Services" GUI (the command window will remain open)
- with the Services GUI start the "Wired AutoConfig" service if it is not running
- in the command window enter "netsh lan show interfaces"

Below is the script I use to suppress the VPN from becoming the default gateway, while allowing for source address routing. I normally run "``VPN_gateway_hide.bat``" **before** starting the VPN.

``VPN_gateway_hide.bat`` attempts to detect whether you have an IPv6 gateway. If not then it makes the IPv6 loopback interface into the IPv6 gateway, so that if the VPN provides an IPv6 gateway, it will not be used by default.

If you want to see what the VPN or the script below add to the routing table you can:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "cmd"
- in the command window enter "route print"

Below there is also a script "``VPN_gateway_show.bat``" to remove the routing table entries added by ``VPN_gateway_hide.bat``.

Microsoft's "[Process Explorer](https://docs.microsoft.com/en-ca/sysinternals/downloads/process-explorer)" utility will be very helpful for checking your setup is working here. It allows you to watch the IP connections being made by a program. So you can ensure that your torrent client is using the VPN. You may want to test using an [Ubuntu Linux torrent](https://ubuntu.com/download/alternative-downloads).

Instead of Processor Explorer, you could also watch IP traffic just using "netstat" in a command window:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "cmd"
- in the command window enter "cls & netstat -ano"
- use "up arrow", "Enter" to repeat this while watching for connections

A connection checking web site such as [https://ipleak.net/](https://ipleak.net/) or [https://mullvad.net/en/check/](https://mullvad.net/en/check/) will allow you to check that you are browsing without (or with) the VPN.

To create each script you can:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "notepad"
- copy the source for the script from this web page and paste it into notepad
- select "File" then "Save" in notepad
- change the "Save as type:" dropdown list to "All Files"
- put the script file name (<u>including the ".bat" suffix!</u>) into "File name:"
- click the "Save" button

The "Type" of the file you created should now be shown as "Windows Batch File". Otherwise delete it and try again. If you need to correct something you can right mouse-click the file and select "Edit".

Both ``VPN_gateway_hide.bat`` and ``VPN_gateway_show.bat`` **<u>must be run as administrator</u>**. To create a Windows Explorer Shortcut that will run the script as administrator you can:
- right mouse-click the file
- select "Create shortcut"
- right mouse-click the shortcut just created
- select "Properties"
- click the "Advanced" button
- set the "Run as administrator" check box
- right mouse-click the shortcut again
- select "Rename" and enter a name that will mean something to you
- right mouse-click the shortcut again
- select "Copy"

Then on your desktop:
- right mouse-click the background
- select "Paste"

Here are the scripts:

===> ``VPN_gateway_hide.bat``:

```

@echo === adding routing table entries to hide VPN ...

@echo.
@echo === routing table before ...
route print

@echo.
@echo === scanning routing table to set gateway variables ...
@echo.

@rem name of temporary file to use when scanning routing table contents
@rem echo %~n0%~x0
@set temp_file_route=%TEMP%\%~n0%~X0.temp.txt
@rem echo %temp_file_route%
@rem pause

@rem scan routing table to determine original IPv4 default gateway
@route print | findstr /r /c:" 0\.0\.0\.0 *0\.0\.0\.0 " | findstr /v /l /c:" On-link " > "%temp_file_route%"
@rem type "%temp_file_route%"
@rem pause
@set GW4_ADDRESS=
@for /f "tokens=3" %%a in ('type "%temp_file_route%"') do @set GW4_ADDRESS=%%a
@rem pause
@erase "%temp_file_route%"
@echo GW4_ADDRESS=%GW4_ADDRESS%
@rem pause
@rem exit /b

@rem scan routing table to determine original IPv6 default gateway
@set GW6_INTERFACE=
@set GW6_ADDRESS=
@route print | findstr /r /c:" ::/0 " | findstr /v /l /c:" On-link " > "%temp_file_route%"
@rem type "%temp_file_route%"
@rem pause
@for /f "tokens=1,4" %%a in ('type "%temp_file_route%"') do @set GW6_INTERFACE=%%a & set GW6_ADDRESS=%%b
@rem pause
@erase "%temp_file_route%"
@rem pause
@rem exit /b

@rem if no original IPv6 default gateway was found, make loopback the IPv6 default gateway
@if "%GW6_INTERFACE%"=="" (
@set GW6_INTERFACE=1
@set GW6_ADDRESS=::
)
@echo GW6_INTERFACE=%GW6_INTERFACE%
@echo GW6_ADDRESS=%GW6_ADDRESS%
@rem pause
@rem exit /b

@rem to override standard IPv4 gateway entries
route add   0.0.0.0 mask 192.0.0.0 %GW4_ADDRESS%
route add  64.0.0.0 mask 192.0.0.0 %GW4_ADDRESS%
route add 128.0.0.0 mask 192.0.0.0 %GW4_ADDRESS%
route add 192.0.0.0 mask 192.0.0.0 %GW4_ADDRESS%

@rem to override standard IPv6 Wireguard gateway entries
route -6 add     ::/2 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 4000::/2 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 8000::/2 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add c000::/2 %GW6_ADDRESS% if %GW6_INTERFACE%
@rem to override standard IPv6 OpenVPN gateway entries
route -6 add     ::/4 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 1000::/4 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 2000::/5 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 2800::/5 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 3000::/5 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add 3800::/5 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add fc00::/8 %GW6_ADDRESS% if %GW6_INTERFACE%
route -6 add fd00::/8 %GW6_ADDRESS% if %GW6_INTERFACE%

@rem to stop transmission sending ipv6=
@rem search for "ipv6=" here:
@rem https://github.com/transmission/transmission/blob/3.00/libtransmission/announcer-http.c
@rem search for "2001:1890:1112:1::20" here:
@rem https://github.com/transmission/transmission/blob/3.00/libtransmission/net.c 
@echo.
@echo === adding routing table entry to stop transmission sending ipv6= ...
route -6 add 2001:1890:1112:1::20/128 fe80::8 if 1

@echo.
@echo === routing table after ...
route print

@if not "%VPN_gateway_hide_NO_PAUSE%" == "" @exit /b
@pause

```

===> ``VPN_gateway_show.bat``:

```

@echo === removing routing table entries to show VPN ...

route delete 0.0.0.0 mask 192.0.0.0
route delete 64.0.0.0 mask 192.0.0.0
route delete 128.0.0.0 mask 192.0.0.0
route delete 192.0.0.0 mask 192.0.0.0
route -6 delete ::/2
route -6 delete 4000::/2
route -6 delete 8000::/2
route -6 delete c000::/2
route -6 delete ::/4 
route -6 delete 1000::/4
route -6 delete 2000::/5
route -6 delete 2800::/5
route -6 delete 3000::/5
route -6 delete 3800::/5
route -6 delete fc00::/8
route -6 delete fd00::/8

@rem entry to stop transmission sending ipv6= 
route -6 delete 2001:1890:1112:1::20/128

@echo.
@echo === routing table after ...
route print

@if not "%VPN_gateway_show_NO_PAUSE%" == "" @exit /b
@pause

```
***

NOTE:

SQUID in Cygwin is no longer maintained and seems to be broken now. So this may no longer work.

The SQUID HTTP proxy (http://www.squid-cache.org/) from Cygwin (https://www.cygwin.com/) can be bound to the VPN interface. Browsers allow you to use HTTP proxies to access the internet. With SQUID running bound to the VPN interface, you can use it to browse over the VPN while the VPN is not the default gateway.

<u>Few people will need or want this</u>. Most people will be happy to just use ``VPN_gateway_show.bat`` to make the VPN the default gateway while they browse.

The Cygwin setup program does not install SQUID by default. You need to select the "``squid``" package. The script assumes that Cygwin in installed in the folder "``C:\cygwin``". 

The script <u>does not need</u> to be run as administrator.

SQUID will listen for connections on the localhost address - 127.0.0.1.

With no arguments, SQUID will listen on port 3128. An alternative port number may be passed as the first argument.

With no arguments or only the port number, <u>the script will scan the routing table to determine the interface index number for the VPN</u>. And then use that to determine the IPv4 and IPv6 addresses of the VPN interface.

It is also possible to specify the VPN interface index using arguments like "``3127 if 69``". Or to specify the IP addresses using arguments like "``3127 addr 10.154.43.13 fd7d:76ee:e68f:a984:6d0d:6138:4715:6c15``". These are useful when there is more than one VPN connection.

Here is the script:

===> ``VPN_SQUID.bat``:

```
: ":" is label for DOS, null command for bash
: <<BASH_START

@set WIN_TEMP=%TEMP%

@rem re-enter in login bash shell with same working directory
@set CHERE_INVOKING=yes
@C:\cygwin\bin\bash -l "%~f0" %*

@pause

@goto :EOF
BASH_START
# ignore carriage return in Windows line endings
set -o igncr #

#################

# set this for DNS method - Google or Cloudflare
#IF_squid_DNS_google=1
IF_squid_DNS_cloudflare=1

#################

#echo current directory ...
#pwd
#echo arguments ...
#echo 1=$1
#echo 2=$2
#echo 3=$3
#echo 4=$4
#echo 5=$5
#echo environment ...
#env
#echo waiting ...
#read

#################

# localhost port to listen on
PORT=3128
if [ "$1" != "" ]; then
PORT=$1
fi
echo ===== ...
echo PORT=$PORT

IF_IDX=
IF_IP4=
IF_IP6=

# no interface index or addresses provided?
# default to current VPN
if [ "$2" == "" ]; then
NETSH_CMD="netsh interface ipv4 show route"
echo ===== using \"$NETSH_CMD\" to determine interface index for VPN ...
$NETSH_CMD
NETSH_LINE=(`$NETSH_CMD | grep " 0.0.0.0/1 "`)
IF_IDX=${NETSH_LINE[4]}

# interface number given?
elif [ "$2" == if ]; then
IF_IDX=$3

# address(es) given?
elif [ "$2" == addr ]; then
IF_IP4=$3
IF_IP6=$4

fi # arguments

#################

echo ===== ...
echo IF_IDX=$IF_IDX

if [ "$IF_IDX" != "" ]; then
NETSH_CMD="netsh interface ipv4 show addresses $IF_IDX"
echo ===== using \"$NETSH_CMD\" to determine IPv4 address for interface $IF_IDX ...
$NETSH_CMD
NETSH_LINE=(`$NETSH_CMD | grep "IP Address:"`)
IF_IP4=${NETSH_LINE[2]}
NETSH_CMD="netsh interface ipv6 show addresses $IF_IDX normal"
echo ===== using \"$NETSH_CMD\" to determine IPv6 address for interface $IF_IDX ...
$NETSH_CMD
NETSH_LINE=(`$NETSH_CMD | grep " Preferred " | grep -v "Other " | grep -v "Temporary "`)
IF_IP6=${NETSH_LINE[4]}
fi

echo ===== ...
echo IF_IP4=$IF_IP4
echo IF_IP6=$IF_IP6

if [ "$IF_IP4" == "" ]; then

echo ===== no VPN interface was found

else

#echo waiting ...
#read

#################

SQUID_OUT_TCP4=$IF_IP4
SQUID_OUT_TCP6=$IF_IP6

if [ "$SQUID_OUT_TCP4" == "" ]; then
SQUID_OUT_TCP4=127.0.0.1
fi

if [ "$SQUID_OUT_TCP6" == "" ]; then
SQUID_OUT_TCP6=::1
fi

if [ "$IF_squid_DNS_google" != "" ]; then

echo ===== using Google DNS ...

SQUID_OUT_UDP4=$IF_IP4
SQUID_OUT_UDP6=$IF_IP6

SQUID_DNS=
if [ "$IF_IP4" != "" ]; then
SQUID_DNS="${SQUID_DNS:+$SQUID_DNS }8.8.8.8 8.8.4.4"
fi
if [ "$IF_IP6" != "" ]; then
SQUID_DNS="${SQUID_DNS:+$SQUID_DNS }2001:4860:4860::8888 2001:4860:4860::8844"
fi

elif [ "$IF_squid_DNS_cloudflare" != "" ]; then

echo ===== using Cloudflare DNS ...

SQUID_OUT_UDP4=$IF_IP4
SQUID_OUT_UDP6=$IF_IP6

SQUID_DNS=
if [ "$IF_IP4" != "" ]; then
SQUID_DNS="${SQUID_DNS:+$SQUID_DNS }1.1.1.1 1.0.0.1"
fi
if [ "$IF_IP6" != "" ]; then
SQUID_DNS="${SQUID_DNS:+$SQUID_DNS }2606:4700:4700::1111 2606:4700:4700::1001"
fi

else

SQUID_OUT_UDP4=
SQUID_OUT_UDP6=
SQUID_DNS=

fi

#################

TEMP_BASE=`cygpath "$WIN_TEMP"`
TEMP_BASE=$TEMP_BASE/IF_squid

#echo TEMP_BASE=$TEMP_BASE

#env
#exit

echo ===== generating SQUID configuration file $TEMP_BASE/squid.conf ...

mkdir -p $TEMP_BASE
#read

cat <<EOF >$TEMP_BASE/squid.conf
EOF

if [ "$SQUID_OUT_TCP4" != "" ]; then
cat <<EOF >>$TEMP_BASE/squid.conf
tcp_outgoing_address $SQUID_OUT_TCP4
EOF
fi

if [ "$SQUID_OUT_TCP6" != "" ]; then
cat <<EOF >>$TEMP_BASE/squid.conf
tcp_outgoing_address $SQUID_OUT_TCP6
EOF
fi

if [ "$SQUID_OUT_UDP4" != "" ]; then
cat <<EOF >>$TEMP_BASE/squid.conf
udp_outgoing_address $SQUID_OUT_UDP4
EOF
fi

if [ "$SQUID_OUT_UDP6" != "" ]; then
cat <<EOF >>$TEMP_BASE/squid.conf
udp_outgoing_address $SQUID_OUT_UDP6
EOF
fi

if [ "$SQUID_DNS" != "" ]; then
cat <<EOF >>$TEMP_BASE/squid.conf
dns_nameservers $SQUID_DNS
EOF
fi

cat <<EOF >>$TEMP_BASE/squid.conf
pid_filename $TEMP_BASE/squid.pid 
http_port 127.0.0.1:$PORT
acl localnet src 127.0.0.1
http_access allow localnet
shutdown_lifetime 1 seconds
buffered_logs off
access_log stdio:/dev/stdout
cache_log /dev/stdout
eui_lookup off
via off
forwarded_for delete
EOF

cat $TEMP_BASE/squid.conf

#read

pushd $TEMP_BASE >/dev/null

echo ===== use Ctrl-C to stop SQUID

echo squid -N -f $TEMP_BASE/squid.conf

squid -N -f $TEMP_BASE/squid.conf

echo ===== SQUID has stopped

fi

```
