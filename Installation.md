## Requirements

- Python3
- Scapy
- root privileges (sudo)

## Installation workflow

- Install [Python](https://www.python.org/downloads/) 3.8 or above
- Install Scapy. For example use below steps to install scapy manually
    - Clone the Scapy [GitHub](https://github.com/secdev/scapy/) repo or download the [zipped](https://github.com/secdev/scapy/releases) release package file to the system.

```shell
git clone https://github.com/secdev/scapy
cd scapy

- OR -

sudo unzip scapy-2.4.5.zip
cd /path-to/scapy-2.4.5/
```

- Next copy the `byteosaurus_hex.py` script from this repository under the scapy directory.

```shell
sudo cp byteosaurus_hex.py /path-to/scapy-2.4.5/
```

- Run the script with sudo

```shell
sudo python3 /path-to/scapy-2.4.5/byteosaurus_hex.py

==================================================
Scapy based packet generator
==================================================

1 -- ICMP
2 -- ARP
3 -- IGMP
4 -- Multicast
5 -- VXLAN
6 -- Load PCAP File
7 -- Exit

Enter your choice (1-7):
```

- Select the desired module (1-7) and follow the prompts.

For detailed examples of each module refer to the [Examples](https://github.com/UchihaItachiSama/scapy-cli/wiki/Examples) section.
