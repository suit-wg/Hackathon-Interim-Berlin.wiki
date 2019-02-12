# infrastructure

[[graphics/hackathon_setup3.png]]

The planned infrastructure consist of a Raspberry Pi hosting the firmware repository and providing connectivity to the local nodes.

The Raspberry Pi acts as a repository for firmware binaries accessible over both CoAP and HTTP.
Participants should be able to upload firmware to the Raspberry Pi to make it accessible to the nodes.

Remote participants will be able to connect to the repository over both HTTP and CoAP.

Locally Nodes will be connected over Ethernet or ieee802.15.4 to the Raspberry Pi. 
It is also possible for participants to connect with their laptop to the setup and use their own device for communication with their nodes.
The Raspberry Pi acts as gateway to the nodes, advertising a separate IPv6 prefix to each network.

#### Repository

The repository is accessible at [http://repo.riot-labs.de](http://repo.riot-labs.de). Files can be uploaded and are accessible over both coap and http. The file size is capped at 1MB to limit the possibility of abuse. Both the filename and the content needs to be unique between uploaded files. Files are accessible over CoAP by their sha1 digest capped at 8 bytes (16 hex chars). It is also possible to let the server post the file to your device over CoAP, using block1 transfers when necessary.  At this moment the "cose sign" checkbox is not yet functional.

Source code of the application can be found [here](https://github.com/suit-wg/SUIT-repository-manager). During the hackathon features can be requested as issue or directly supplied as pull request.

#### Technical details

*Repository website*: [http://repo.riot-labs.de](http://repo.riot-labs.de) (*IPv6-only!*)

##### Network information

  - Participant wired:
    - 2001:470:749d:1002::1/64
    - switch port 2-6,13-18 (left block)
  - Node wired:
    - 2001:470:749d:1001::1/64
    - switch port 7-12,19-24 (right block)
  - ieee802.15.4
    - 2001:470:749d:2::1/64
    - channel 26 page 0
    - Pan ID `0x0023`

Participant and node network is separated to prevent laptop from unintentionally interfering with the nodes and vice versa.

### RIOT SUIT setup

The RIOT implementation plans to use a setup for OTA updates consisting of a [SAMR21-xpro](https://github.com/RIOT-OS/RIOT/wiki/Board:-Samr21-xpro) board connected over wireless ieee802.15.4/6lowpan.
Manifests are pushed to the node over CoAP.
In response to the manifest, the node pulls in the firmware specified by the manifest URI over CoAP.

### mbedOS SUIT setup

The mbedOS implementation plans to use a setup consisting of a [K64F](https://os.mbed.com/platforms/FRDM-K64F/) board connected over ethernet.
