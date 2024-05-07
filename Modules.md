## Modules Overview

Currently following packet generation modules are available.

| Module | Sub-modules | Random packet</br> generation | VLAN Tagging | Multiple Flows | Class of Service (CoS)</br> marking |
| ------ | ----------- | :-------------------------: | :------------: | :--------------: | :--------------------------: |
| ICMP | <ul><li>Request</li><li>Response</li></ul> | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| ARP | <ul><li>Request</li><li>Reply</li></ul> | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| IGMP | v1<ul><li>Membership Query</li><li>Membership Report</li></ul></br>v2<ul><li>Membership Query, General</li><li>Membership Query, Group-Specific</li><li>Membership Report</li><li>Leave Group</li></ul></br>v3<ul><li>Membership Query, General</li><li>Membership Query, Group-Specific</li><li>Membership Query, Group-and-Source-Specific</li><li>Membership Report</li><li>Leave Group</li></ul> | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Multicast |  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| VXLAN | <ul><li>Vxlan - Inner ICMP</li><li>Vxlan - Inner UDP</li><li>Vxlan - Inner TCP</li><li>Vxlan - Inner ARP</li></ul> | :white_check_mark: | :x: | :white_check_mark: | :x: |
| Pause Frame</br>(802.3x) |  | :white_check_mark: | :x: | :white_check_mark: | :x: |
| Priority Flow Control</br>(802.1Qbb) |  | :white_check_mark: | :x: | :white_check_mark: | :x: |
| MPLS | <ul><li>MPLS - Inner ICMP</li><li>MPLS - Inner UDP</li><li>MPLS - Inner TCP</li><li>MPLS - Inner ARP</li></ul></br>Pseudowire Control Word option available | :white_check_mark: | :x: | :white_check_mark: | :x: |
| Load PCAP File | Edit and replay<ul><li>All Packets</li><li>Specific IP flows</li><li>Specific Non-IP flows</li></ul></br>Replay the same pcap | :x: | :x: | :white_check_mark: | :x: |

Each of these module can be accessed from the primary menu. The sub-modules will be accessible within the respective module menu.
