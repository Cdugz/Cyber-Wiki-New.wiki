LAB-1

- I started off by opening vSphere and configuring the firewall's WAN and LAN.
- Went through the Pfsense console and verified matching LANs and MAC Addresses, and set IPs.
- Then configured the LAN for the Windows 10 VM.
- Then I renamed the Windows VM inside the VM.
- Created an Admin account within the VM.
- Navigated (with the help of some other students) to the IPv4 properties tab and configured it accordingly.
- Then entered the LAN into the search bar of the VM and realized I forgot the login credentials.
- Jumped through a few hoops, got back into the pfsense console and reset the login back to the default.
- Logged into Pfsense and set up the Wizard.

LAB-2

- Starting off the VCenter VMs were down, so we had to use VMWare Workstation to complete the lab.
- I then opened the server and began to configure it and the DNS Settings, (ips, domain names, etc.)
- Then, I installed ADDS and set it up, running into no issues, going through the Wizard.
- Added DNS records, such as forward lookup and reverse lookup.
- I set my hostname on my Workstation, created two new users, one admin, and the other not.
- Then added my workstation to my domain, and began the final part of the lab.

LAB-3

- To begin I recompleted LAB-2 on VCenter and began LAB-3
- I then configured the network settings and added a privileged user to the dhcp01.
- Specifically, I obtained root privilege and then used the command 'nmtui' to open the configuration menu and went to the Network Configuration tab, before inserting the given IP information.
- Then I tested and verified my connectivity by pings, and then added dhcp01 to the dns list for ad01.
- Then I remote controlled dhcp01 from wks01 and completed the lab.

Linux Permissions

- To create users: useradd "name", then do: passwd "name", and create password.
- To add users to a group: usermod -aG "group" "name"
- to create directory: mkdir home/"directory name"
- to create file in directory: echo "...." > /home/"directory name"/"filename"
- to allow certain group permissions to a file within a directory: sudo chown root:"group name" /home/"directory name"

LAB-4

- I began the lab by installing and using PuTTY to connect to my DHCP and then used that to install DHCP services on my DHCP.
- While configuring and starting the DHCP I ran into trouble and had to take a break and then realized it was all just because of an extra zero.
- Then configured the firewall to allow the DHCP traffic through.
- Changed my workstation's ethernet settings from static to dynamic.
- Then captured the DNS and DHCP packets in wireshark and finished the lab.

LAB-5 (Assessment Chart)
![assessmentdiagram drawio](https://github.com/user-attachments/assets/a7165d38-ee43-4ed0-af86-63bf9c7351af)

DCHP is Down!
- I started by installing DHCP Server onto my ad02 VM, and set it up, before also setting up the DHCP Server Tools on fs01, and open DHCP through Tools, and added server, added the authorized DHCP server,  and then added a new scope, added the Usable Host IPs, and the Subnet Mask, configured the lease, and then added the default gateway IP, and connected it to the domain. 

Apache Lab

To Join a Linux System to a Domain

- First install realmd using this code as a sudo user: (yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd)
- Then, use this code: (realm join --user=(your domain admin name, such as; assessment-adm)@(your domain.local in caps; ASSESSMENT.LOCAL) (your domain.local again, but not in caps; assessment.local)
- Then, to verify a successful join, type: (realm list) and then go to your active directory users and computers and find the added system.

To Install Apache (httpd) 

- To begin, use the code: (yum install httpd)
- Then add ports 80/tcp and 443/tcp.
- Then use systemctl to start the httpd daemon.
- Then test it by opening a page on a browser with your Linux Server hostname in the searchbar, such as: http://web01-test, and if it comes up with a page that says Testing 123, or some kind of other placeholder page, it worked, if it says no connection, check the status of your httpd using: (systemctl status httpd).
