No specific definition of VLAN tag. We assume TPID 0x8100, but it is not specified anywhere
Yes, 0x8100 is the hardcoded value
Are priority-tagged packets “tagged” or “untagged” for the purposes of DROP_TAGGED/DROP_UNTAGGED
Are there any additional packet verification rules? For example, how should the following packets be treated:
Ethernet packets with MACSA[40]==1 (multicast source address)
Ethernet packets with MACSA==00:00:00:00:00:00
Ethernet packets with MACDA==00:00:00:00:00:00
Ethernet packets with MACSA == MACDA
Ethernet packets with LLC/SNAP encapsulation (esp. with ProtocolID=0x0800)
