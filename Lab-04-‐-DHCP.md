DHCP uses a process known as DORA. In Wireshark, a successful IP assignment usually has a pattern of 4 packets.

* Discover - The client broadcasts a request looking for an available server
* Offer - The server responds with an offered IP address configuration
* Request - The client accepts the offer and requests the specific address
* Acknowledge - The server acknowledges the request and finalizes the lease

To capture DHCP traffic in Wireshark, force a new IP request to generate traffic by opening Command Prompt or PowerShell and running ipconfig/release, followed by ipconfig/renew

Because DHCP runs over UDP, packets exclusively use ports 67 & 68 in Wireshark, but it has its own filter option.
