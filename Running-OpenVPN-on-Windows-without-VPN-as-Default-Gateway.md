There is a more explanatory (but dated) guide about this here:

https://github.com/tool-maker/VPN_just_for_torrents/wiki/Guide-to-Setting-Up-VPN-Just-for-Torrenting-on-Windows

***

You may not want to have a VPN as the default gateway. You may wish to use only certain programs over the VPN. In order to do this you need to suppress the VPN from becoming the default gateway and set up routing to allow "**source address routing**". **<u>Below there is a script to set this up</u>**, and another to remove this again.

Then **<u>the client programs meant to use the VPN must be bound to the VPN interface IP address</u>**. The client program has to provide this capabilty. Torrent clients like uTorrent, qBittorrent, transmission, deluge and Vuze provide this. It is also possible to bind the SQUID HTTP proxy (http://www.squid-cache.org/) from Cygwin (https://www.cygwin.com/) to the VPN interface. 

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

The script ``VPN_gateway_hide.bat`` below works because of <u>the way Windows handles source address routing</u>. If the program is bound to a source IP address, that IP address is used as the source IP address for connections sourced from that socket and the adapter associated with that source IP is used as the source interface. <u>The route table is searched but **only for routes that can be reached from that source interface**</u>. When OpenVPN starts, it will attempt to override the default gateway by adding routing table entries that will mask the original default gateway. ``VPN_gateway_hide.bat`` adds routing table entries that mask the entries added by OpenVPN. So the default gateway remains in effect. <u>When a program is bound to the VPN IP address, the routing table entries added by ``VPN_gateway_hide.bat`` will be ignored, and the VPN will be used</u>. The routing table entries added by ``VPN_gateway_hide.bat`` are temporary, and will be gone after a Windows restart.

<u>For torrenting you will want a VPN provider that forwards incoming ports</u>. Most do not. But there are several that do this very well. Note that some VPN providers assign forwarded ports dynamically. So you have to change the client program's configuration repeatedly. You may want to avoid these.

Windows will consider the OpenVPN network interface to be a "public" network. So <u>for port forwarding to work, your torrent client needs Windows Firewall permission to receive connections on a "public" network</u>. A simple way to do this is to remove the existing firewall entries for the program. Then when the program is restarted you will be prompted again asking whether to allow connections from "private" and "public" networks. To start Windows Firewall:
- right mouse-click the Windows "Start" button
- select "Run"
- enter "WF.msc"

If you are using uTorrent, uTorrent (older releases at least) will ignore your instruction to bind the VPN and use the default gateway if the address you specify does no﻿t exist. It is possible to block uTorrent from using the real gateway with Windows Firewall. See the longer guide linked to above.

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

@echo.
@echo === routing table after ...
route print

@if not "%VPN_gateway_show_NO_PAUSE%" == "" @exit /b
@pause

```
