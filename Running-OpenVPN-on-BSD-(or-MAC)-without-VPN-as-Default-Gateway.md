Besides Windows and Linux, I have also set up the routing scheme that leaves the real interface as the default gateway and allows source address routing on BSD using the PF firewall. I believe MAC uses PF as well (https://en.wikipedia.org/wiki/PF_%28firewall%29#Ports). So maybe the same method will work for MAC.

I have never used MAC. And I do not have a BSD system set up as I write this. So I will just outline what I recall doing.

I started the OpenVPN connection the same way as I did in my Linux example. So the VPN did not become the default gateway. The routing table entries OpenVPN normally adds were suppressed using `--route-noexec`.

Then I needed to set up source address routing. See:

https://www.freebsd.org/cgi/man.cgi?query=pf.conf

"from \<source\> port \<source\> os \<source\> to \<dest\> port \<dest\>

This rule applies only to packets with the specified source and destination addresses and ports.

Addresses can be specified in CIDR notation (matching netblocks), as symbolic host names, interface names or interface group names, or as any of the following keywords:

..."

"route-to

The route-to option routes the packet to the specified interface with an optional address for the next hop. When a route-to rule creates state, only packets that pass in the same direction as the filter rule specifies will be routed in this way. Packets passing in the opposite direction (replies) are not affected and are routed normally."

I used a sequence of commands similar to this:

```
cat <<EOF >my_pf_rules
pass out route-to (tun0 10.4.0.1) from 10.4.36.17
EOF
cat my_pf_rules
sudo pfctl -a VPN -F rules
sudo pfctl -a VPN -f my_pf_rules
sudo pfctl -a VPN -s rules

```
In that `tun0` was the name of the local interface for the VPN and `10.4.0.1` was the gateway IP address for the VPN. And `10.4.36.17` was the IP address of the local interface for the VPN, to which the torrent client would need to be bound. I did not do this for IPv6 at that time.

In the commands above "VPN" is the name of an "anchor" that I had placed in the top level set of PF rules. I added a command like this:

```
...
anchor VPN
...

```
This way when the VPN comes up you can clear out any rules already existing for that anchor and add rules with the IP addresses for that VPN connection.

PF can do NAT as well. So you should be able to create the illusion of a fixed local VPN IP address in a similar way to what my Linux example does. But I did not try that.

***

For completeness, for BSD you could also do this using `ipfw`or `setfib`. MAC does not seem to have these.

For `ipfw` the commands I used were similar to these:

```
sudo ipfw delete 00050
sudo ipfw add 00050 fwd 10.4.0.1 all from 10.4.36.17 to any
sudo ipfw list

```
I would not recommend using `setfib`.
