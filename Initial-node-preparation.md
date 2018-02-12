
### 1. Create repo file
The OpenStack nodes need to have a pointer added in their yum configuration to allow them to pull the OpFlex software from the Repo Server. Create the /etc/yum.repos.d/opflex.repo file with the following content, substituting the IP address of your Repo Server in the lines with the baseurl statement:


`[opflex]`

`name=opflex repo`

`baseurl=http://<ip address>/opflex`

`failovermethod=priority`

`enabled=1`

`gpgcheck=0`

With this configuration in place, check to see if the repo is working properly and verify there are no errors:

`yum makecache`


### 2. Opflex interface configuration

The OpenStack Neutron and Compute servers require an ACI-connected network interface configured for 802.1Q VLAN tagged traffic matching the Infrastructure (infra) VLAN of the ACI fabric. This interface can be configured as a Linux sub-interface in the operating system, or the tagging function can be offloaded to a virtual NIC (vNIC), if using Cisco UCS servers with Cisco VIC cards. If using a Cisco VIC card, disable the local LLDP functions on the VIC. For detailed information on configuring Cisco C-Series servers for VPC connections to ACI using Cisco VIC cards with VLAN tagging, see Manually Configure the Host vPC, on page 49.

Note
To use a Linux-level sub-interface for the infra VLAN, create an interface configuration file using the name of the parent physical or bond interface followed by a period and the number of the ACI infra VLAN. The default infra VLAN on an ACI fabric is 4093. For example, if the parent interface was named eth1, the configuration file for the sub-interface would be /etc/sysconfig/network-scripts/ifcfg-eth1.4093. Example contents for this configuration file are below:

`PERSISTENT_DHCLIENT=1`

`DHCPRELEASE=1`

`DEVICE=eth1.4093`

`ONBOOT=yes`

`PEERDNS=yes`

`NM_CONTROLLED=no`

`MACADDR= <MAC address of parent interface> (Optional)`

`TYPE=Ethernet`

`BOOTPROTO=dhcp`

`VLAN=yes`

`ONPARENT=yes`

`MTU=1600`
