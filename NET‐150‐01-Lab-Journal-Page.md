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


