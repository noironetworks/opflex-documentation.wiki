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

### Step 3. Disable agents

Disable the openvswitch agent on the node using the following commands.

`systemctl stop neutron-openvswitch-agent`

`systemctl disable neutron-openvswitch-agent`

### Step 4. agent-ovs configuration

The agent-ovs service reads its configuration from the /etc/opflex-agent-ovs/opflex-agent-ovs.conf file, and the conf.d subdirectory allows granular override of specific settings in that file using smaller JSON-formatted files. Create a new /etc/opflex-agent-ovs/conf.d/10-opflex-connection.conf file with the example contents below:

Example:
The agent-ovs service reads its configuration from the /etc/opflex-agent-ovs/opflex-agent-ovs.conf file, and the conf.d subdirectory allows granular override of specific settings in that file using smaller JSON-formatted files. Create a new /etc/opflex-agent-ovs/conf.d/10-opflex-connection.conf file with the example contents below:

Example:
The agent-ovs service reads its configuration from the /etc/opflex-agent-ovs/opflex-agent-ovs.conf file, and the conf.d subdirectory allows granular override of specific settings in that file using smaller JSON-formatted files. Create a new /etc/opflex-agent-ovs/conf.d/10-opflex-connection.conf file with the example contents below:

Example:


{

    "opflex": {

        "domain": "comp/prov-OpenStack/ctrlr-[<APIC_SYSTEM_ID>]-<APIC_SYSTEM_ID>/sw-InsiemeLSOid",

        "name": "<hostname of this system>",

        "peers": [

            {"hostname": "10.0.0.30", "port": "8009"}

        ],

        "ssl": {

            "mode": "encrypted"

        }

    }

}


where:

<APIC_SYSTEM_ID> is the unique name for identifying the OpenStack cluster, discussed earlier.

\<hostname of this system\> is the Linux server hostname local to each of the OpenStack hosts.




