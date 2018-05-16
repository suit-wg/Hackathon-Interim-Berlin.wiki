# infrastructure

[[graphics/hackathon_setup.png]]

The planned infrastructure consist of a Raspberry Pi providing the main connectivity to the connected nodes.
Nodes will be connected over ethernet or ieee802.15.4 to the Raspberry Pi. 
The Raspberry Pi acts as gateway to the nodes, advertising a separate IPv6 prefix to both networks.

The Raspberry Pi acts as a repository for firmware binaries accessible over both CoAP and HTTP.
Participants should be able to upload firmware to the Raspberry Pi to make it accessible to the nodes.

### RIOT SUIT OTA

The RIOT setup for OTA updates consists of a samr21-xpro node connected over ieee802.15.4/6lowpan.
Manifests are pushed to the node over CoAP.
In response to the manifest, the node pulls in the firmware specified by the manifest URI over CoAP.
