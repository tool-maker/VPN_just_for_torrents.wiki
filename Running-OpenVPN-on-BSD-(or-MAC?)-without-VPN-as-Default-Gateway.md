Besides Windows and Linux, I have also set up the routing scheme that leaves the real interface as the default gateway and allows source address routing on BSD using the PF firewall. I believe MAC uses PF as well (https://en.wikipedia.org/wiki/PF_%28firewall%29#Ports). So maybe the same method will work for MAC.

I have never used MAC. And I do not have a BSD system set up as I write this. So I will just outline what I recall doing.

See:

https://www.freebsd.org/cgi/man.cgi?query=pf.conf

"from \<source\> port \<source\> os \<source\> to \<dest\> port \<dest\>

This rule applies only to packets with the specified source and destination addresses and ports.

Addresses can be specified in CIDR notation (matching netblocks), as symbolic host names, interface names or interface group names, or as any of the following keywords:

..."

"route-to

The route-to option routes the packet to the specified interface with an optional address for the next hop. When a route-to rule creates state, only packets that pass in the same direction as the filter rule specifies will be routed in this way. Packets passing in the opposite direction (replies) are not affected and are routed normally."

I used a sequence of commands similar to this:

`cat <<EOF >my_pf_rules
pass out route-to (tun0 10.4.0.1) from 10.4.36.17
EOF
cat my_pf_rules
sudo pfctl -a VPN -f my_pf_rules
sudo pfctl -a VPN -s rules
`