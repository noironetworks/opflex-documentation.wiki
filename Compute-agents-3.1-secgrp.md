## Installing and Configuring the OpFlex and Host Agents

This section describes how to install and configure the OpFlex and host agents.

Noe: Compute nodes require installation and configuration of the Neutron OpFlex Agent, and the OpFlex Agent that programs OVS (agent-ovs). You may also want to deploy these agents on the controller/network nodes if dataplane needs to be extended to the controller/network nodes.

### Step 1. Install packages
Install the neutron-opflex-agent and agent-ovs from the repo

`yum install neutron-opflex-agent agent-ovs`

### Step 2. openvswitch-agent.ini
Ensure that the /etc/neutron/plugins/ml2/openvswitch_agent.ini file contains the following settings in the example below

`[ovs]`

`enable_tunneling  =   False`

`integration_bridge =  br-int`

Also ensure the configuration lines for tunnel_bridge, vxlan_udp_port and tunnel_types are deleted or commented out.

### Step 3. Disable neutron agents

Disable the openvswitch agent on the node using the following commands.

`systemctl stop neutron-openvswitch-agent`

`systemctl disable neutron-openvswitch-agent`

