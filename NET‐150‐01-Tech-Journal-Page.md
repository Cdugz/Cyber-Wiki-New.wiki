LAB 1-1
- I booted up VMware Workstation and began the lab.
- I used the command ipconfig/all and noted down my IPv4 Address, Subnet Mask, Default Gateway, Physical Address, and DNS servers.
- I then pinged google and took a screenshot of the successful ping.
- I then used the command tracert on google and noted down the number of hops.
- I then used the command nslookup on bing and noted down the number of ip addresses.
- Then, I did the same thing for champlain.edu

LAB 2-1
- I signed up for Cisco Packet Tracer and began the lab.
- I opened the Misc Device tab and selected the 2960 before dragging and dropping two of them into the center of the screen.
- I then switched to the End Devices tab and selected PC before adding six of them, three on each side of the 2960s.
- I then selected the Copper Straight-Through and connected the PCs to the 2960s by selecting the ethernet.
- After doing that I selected the Copper Cross-Over and connected the 2960s together.
- I then added a text entry and entered my name after configuring PC 0 and PC 1.


LAB 2-2 
- What is a MAC address and what are its components? A MAC address is a unique identification number assigned to your computer upon creation. A MAC address consists of 12 hex digits.
- How to get a MAC address. You can view your computer’s MAC address by opening command prompt and typing ipconfig/all.
- What is Wireshark and how to use it? Wireshark is a software that can be used to capture packets. You can capture packets from either computers or websites by pinging the web address or the MAC address.
- How to find a protocol in Wireshark. You can search the bar at the top or use CTRL-F and type in the specific protocol.


LAB 3-1
- Using Kali, I made note of my default gateway.
- I sent arp requests and figured out how to change the filter to show exclusively arp responses.
- I then sent arp requests to my partner and received his response and made note of it.


LAB 3-2
- Booted up kali and wireshark and pinged google’s ip at 8.8.8.8 and received packet replies.
- I then wrote down the MAC addresses and put them onto the lab document.
- Partnered up with Sam Slack and sent pings back and forth and recorded the MAC addresses.


LAB 4-1
- I opened CISCO Packet Tracer and placed down four PCs and a 2950-24 switch.
- I then configured the PC’s and added IP addresses to them, before this, I jotted down the MAC addresses in my Lab deliverable.
- I then connected the PCs and the switch using the copper straight-through wire and connected them to the Fast Ethernet 0/10 - 0/13 ports.
- After doing that, I pinged computer 3 from computer 0 and screenshotted my successful ping.
- I then opened up the command area for the switch and typed “show mac-address table”, but nothing popped up. With some help, I then pinged every computer from computer 0 and it caused the mac address table to fill up. I took a screenshot of that and of the computers hooked up to the switch. 


LAB 4-2
- Opened packet tracer and configured the ip and subnet addresses of the three PCs.
- Then, configured the ip addresses of the ethernet ports in the switch.
- Pinged the two other computers from computer 0 and screenshotted the successful pings.
- Started simulation mode and pinged computer 1 and screenshotted the ICMP packets.
- I then wrote down the MAC addresses of the packets going to and from the switch.
- Finished the remaining questions on the lab assignment.

LAB 4-3
- Opened packet tracer and set up the lab according to the image, using a laptop, server, router, and two switches.
- Connected all the devices, plugged in their ip and default gateways.
- Pinged the server from laptop - success.
- Opened internet browser on the laptop and typed in the server’s ip until I received a http response.
- Took a screenshot of the packet details, including the MAC addresses.
- Then I saved the NVRAM and restarted the router in the physical tab, and checked if the IPs that I had put in were still there. - they were.


LAB 5-1
- Opened packet tracer and set up the lab according to the instructions, using multiple computers, a switch, and a router.
- I then configured all the IP addresses and default gateways in the computers, switch, and the router.
- After doing that I pinged from the computer named Ping Me!, to the computer named Hello!, and added a screenshot to the lab document.
- I then installed a sniffer and connected it to the system and viewed the captured packets.
- After doing that I changed the switch to a hub.
- Deliverable 5: What was different about the sniffer information when it was connected to a hub? 3 points The information was a lot less cluttered and was more filtered even though I didn’t have a filter on. It was a single ARP request followed by four ICMP replies, rather than the same ARP and ICMPs inside a sea of other protocols.

LAB 6-2
- Opened packet tracer and set up the lab according to the video, using six computers, three switches, and three routers.
 - Configured the IPs according to the video.
 - Then pinged the computers labeled Skiff1 and SkiffLast from both computers labeled Joyce1 and Joyce Last and captured a screenshot.
- Attempted to ping SkiffLast from computer FosterLast but had issues with the IP and couldn't figure it out, after spending about an hour going through troubleshooting.

LAB 10-1
- Opened packet tracer and opened my lab from LAB 9-1 and erased the static routes.
- I then opened up the CLI menu on all routers and did the following; exited config mode, and then typed the command 'version 2', to enter RIPv2.
- After doing that I entered the new RIP address and connected the networks, testing and successfully receiving pings and packets through the routers.
- Then I opened the CLI menu again on all routers and typed the command 'show ip route' and documented what I saw.
- I then clicked on one such packet moving from my West Router (R1) to my Central Router (R2) and documented the packet contents.
- I did the same for a packet moving from my East Router (R3) to my Central Router (R2).

LAB 11-1
- Opened the already laid-out lab and configured the VLANs on each switch; 10 for ENG, 20 for MKT, and 30 for ACT.
- I then configured the gigabit ports into Trunk and enabled my custom VLAN channels, and then connected each PC to the switch, and the switches to each other using the Trunk port.
- I then tested connections using PDUs.
- Then I opened the command prompts on select computers and pinged others and took screenshots.
- I then saved the file for LAB 11-1 (part 2)

LAB 12-1
- I set up the wireless router through its settings, putting in IPs and security settings like my network name and password.
- I then connected each laptop to the wireless network through the wireless setup on the laptops
- I connected the web server, and router, and wireless router together using the cross-over wires.
- I then set the IPs on the router and web server.
- I then ran into trouble trying to get onto the web browser using the laptops even though everything was correctly connected. I then found out the issue was because I was typing a website name into the web browser and not the IP of the web server, as I had forgotten about not having DNS.



08/30/24

Intro to OSI Model

Open Systems Interconnection is a network protocol framework that uses 7 layers.
1. Physical Layer
2. Datalink Layer
3. Network Layer
4. Transport Layer
5. Session Layer
6. Presentation Layer 
7. Application Layer
Please Do Not Throw Sausage Pizza Away

Application Layer (layer 7)
Network: The data that the computer is sending/receiving.
“I would like to visit the webpage [www.google.com](http://www.google.com/)”
Presentation Layer (layer 6) 
Network: Compression, Encryption, other encoding.
Session Layer (layer 5)
Network: Session set up and teardown.
Transport Layer (layer 4)
Network: Port Numbers tell the receiver what application the data is for.
Port 80 - HTTP Web Traffic
Port 25 - SMTP E-mail
Port 22 - SSH 
Network Layer (layer 3)
Network: IP addresses of sender and receiver.
Datalink Layer (layer 2)
Network: Defines how the packets get onto the media.
When is it safe to send - prevent collisions.
Is the recipient ready to receive?
Physical Layer (layer 1)
Network: Physically send the bits over media.
Copper Wires
Fiber Optic
Radio Waves

Why OSI Matters
Helps narrow down problems.
Is it a physical issue or something with the application?
Computer programming.
When developing an application, which other layers does it need to work with?
Tech vendors selling new products.
Will often refer to the OSI model to help customers understand which layer their products work with.
Or whether it works “across the stack”

Why use a layered model?
One universal protocol for all data transmission is inefficient.
Dividing protocols into layers helps:
Both protocol designers and implementers manage the complexity.
To concentrate on one aspect of communication at a given time.
Assists in protocol design, because protocols that operate at a specific layer have defined information that they act upon and a defined interface to the layers above and below.
Fosters competition because products from different vendors can work together.
Prevents technology or capability changes in one layer from affecting other layers above and below.
Provides a common language to describe networking functions and capabilities.

IPv4 = xxx.xxx.xxx.xxx (each is 0-255)

IPv6 = yy:yy:yy:yy:yy:yy (y= 0-9, A-F)

TCP and UDP are Protocol Sweeps



OSI and Packets

When we consider OSI and modern networking;
Protocol information is appended or prepended to the data we send.
Devices inspect and may change, the relevant header for that protocol/layer.
This process is known as encapsulation.

LANs and Network Topologies

WAN - Wide Area Network
LAN - Local Area network
MAN - Metropolitan Area Network
PAN - Personal Area Network

A LAN is a computer network that interconnects computers within a limited area such as a residence, school, laboratory, university campus, or office building.

In contrast, a WAN;
Typically covers a larger geographical area.

LANs;
Ethernet: Protocol and standards used for wired communications.
Wi-Fi: Protocol and standards used for wireless communications.

Bus Topology;
Uses a Coaxial cable, and the cable would string from one device to the next.

Ring Topology;
Not commonly used on traditional LANs.
It may be found in factories and other specified networks.
Each system gets its turn = no collisions and is predictable.

Mesh Topology;
Network devices are heavily interconnected.
Highly redundant paths
Great for networks that cannot go down for any reason.
Very complicated and expensive.

Star Topology;
Very common in modern LANs.
One central device that everything connects to.
Cable breaks only affect one node.
Nodes don’t have to share a cable to the central device.

Star-Mesh Hybrid Topology;
Balance of efficiency and redundancy.
Star is used to connect user devices.
But backbone devices are meshed.


MAC Addresses are used by NICs to send data from one device to the next.

Remember - a LAN allows connections of devices on the same local network.
This means that devices on a LAN can only communicate “NIC-to-NIC”
NICs will only pay attention to packets with it’s own MAC address as the Destination MAC.
OR - Layer 2 Broadcasts with all FF’s in the Destination MAC.

Hubs are “dumb” Layer 1 devices.
They do not inspect any packet addresses - just send all packets out all ports.
In this example, the packet for PC3 (mac address) will go to all PCs.
The NICs will accept or discard based on the MAC.

Most modern LANs use a “switched star” topology.
In these networks, “switches” connect devices.
Switches are Layer 2 devices - and inspect packets for MAC addresses.
Keep track of which MAC addresses are connected to which physical ports.

Switches store MAC addresses and Port information in a table.
Different names for the table;
CAM Table
MAC Table
Lookup Table

Hubs vs. Switches;

Ethernet Hubs (almost obsolete)
Layer 1 device - Examine only the bits.
Whatever comes in one interface is forwarded out all other interfaces. (except the one it came in on.
Half-duplex interfaces - only one device can send or we have a collision.

Ethernet Switches
Layer 2 device - Examine Ethernet frames.
Mac Address Tables - Filter or flood Ethernet frames.
Flood - Ethernet broadcasts and unknown unicasts.
Unknown unicast is when the Destination MAC address is not in the switches MAC address table.
Full-duplex interfaces - Can both send and receive at the same time - NO collisions.

So how do systems in a LAN find each other’s MAC addresses?
	They ask, with ARP.

Address Resolution Protocol (ARP)

Imagine Computer A wants to communicate with Computer C.
How does it know Computer C’s MAC address?

Computer A only knowns Computer C’s IP address (or hostname), but NICs will only pick up packets with their MAC address. So Computer A has to get Computer C’s MAC.
It sends a Broadcast to all F’s in the MAC address - asking who is using 192.168.1.12 (Computer C). Computer C responds to Computer A with its MAC.

ARP asks every computer within its reach for its MAC address until it finds the one it needs.
It would be inefficient to ARP Broadcast for the same IP over and over again.
Operating Systems use ARP Cache to store the MAC address of recently resolved IP addresses.
ARP command will show info on the cache.

Based on our lab observations - what happens when a system tries to connect to a system on a different network?

The systems send an ARP request to the Default Gateway
The Layer 2 Header (Source and Destination MAC) are always addressed for direct NIC-to-NIC communication
So even if the packet is intended for Google, the destination MAC will always be the next NIC.
As a packet crosses networks - the Layer 3 Header (IP) stays the same but…
The Layer 2 Header (MAC) is re-written as it crosses each router.

Routing and Routing Protocols

Routers are devices that transfer packets between different networks.
IP network uses the Net ID portion of the IP address to identify the specific network.

Having no routers would be like having no Post Offices
There would only be 1 zip code for the entire network.
All systems would be in the same Broadcast Domain.
So, broadcast protocols like ARP would go to all systems.

Routers inspect the Layer 3 header of packets,
Makes decisions based on the IP  networks address information in the packet.

Switching and Routing Tables

Switching is Layer 2
Look at Layer 2 headers and monitor the MAC address.
Switches keep track of MAC addresses and the ports they are on.
Will forward packets to the appropriate port based on MAC.

Routing is Layer 3
Builds table of Network IDs and the IP of the next router in that direction.
Inspects packets for NetID of IP address and forwards to next router on the way.
Does not need to know the who path, just the next router.


At a minimum, router tables need to have;
Network Address: The address of a network.
Subnet Mask: The subnet mask for that network - so that it knows how many bits are in the net ID.
Next Hop: IP address of a neighboring router it can send the packet to it to reach the network.
Interface: Which of the routers own physical interfaces can send the packet out to reach the Next Hop.

May also contain other data like distance (how many hops to the network) and preference if there are more than one entries for the same route.

Default Route - or Gateway of Last Resort
Routers can also add a default route to their table.
This route will be used by default if the destination network is not in the table.
This is commonly used to send all internet traffic to ISP.
That way, routers on a network  like Champlain only need to know the internal Champlain network addresses.
All other networks can be sent to the ISP.


How are Routing tables built?

Direct Connection: Automatically added to table.
Static:
Network admins can type them into the router configuration.
E.g.: ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1
Does not scale well - imagine having to do that for 100s of networks on dozens of routers.

Dynamic: 
Use protocols so that the routers can send routing table information to their neighbors!

Routers have multiple NICs!


