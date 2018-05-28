# infrastructure

[[graphics/hackathon_setup3.png]]

The planned infrastructure consist of a Raspberry Pi providing the main connectivity to the connected nodes.
Nodes will be connected over ethernet or ieee802.15.4 to the Raspberry Pi. 
The Raspberry Pi acts as gateway to the nodes, advertising a separate IPv6 prefix to both networks.

The Raspberry Pi acts as a repository for firmware binaries accessible over both CoAP and HTTP.
Participants should be able to upload firmware to the Raspberry Pi to make it accessible to the nodes.

### RIOT SUIT setup

The RIOT implementation plans to use a setup for OTA updates consisting of a [SAMR21-xpro](https://github.com/RIOT-OS/RIOT/wiki/Board:-Samr21-xpro) board connected over wireless ieee802.15.4/6lowpan.
Manifests are pushed to the node over CoAP.
In response to the manifest, the node pulls in the firmware specified by the manifest URI over CoAP.

### mbedOS SUIT setup

The mbedOS implementation plans to use a setup consisting of a [K64F](https://os.mbed.com/platforms/FRDM-K64F/) board connected over ethernet.
