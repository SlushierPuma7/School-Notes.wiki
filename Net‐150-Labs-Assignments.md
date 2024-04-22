<html>
    <body>
        <p>This Page is going to contain Labs and Assignments.</p>
        <h1>Lab 1-1</h1>
        <ul>
            <li>Summary: In this Lab, we used ping, tracert, and nslookup to look up and test IP addresses of the Windows VM and websites.</li>
            <li>Ping: Sends packets to the IP address addressed to check connectivity.</li>
            <li> Tracert or traceroute: Traces the route that the packets travel(routers) to reach the intended destination.</li>
            <li>nslookup: finds the IP addresses of websites.</li>
            <li>ipconfig: shows the wifi details of the computer, such as IPv4, subnet mask, and default gateway.</li>
            <li>IP address when running tracert is the first sequence in the line. That is the only problem that I ran into. I asked around till I confirmed that the first sequence was the IP address.</li>
        </ul>
        <h1>Lab 2-1</h1>
        <ul>
            <li>Summary: In this lab, we used Cisco's Packet Tracer to get a brief understanding of how the application works and how to operate within it.</li>
            <li>You deploy workstations and switches in packet tracer by being in the network section in the bottom right and going to switches in the sub-category called switches.</li>
            <li>To connect the devices with cables, you want to click on the red thunderbolt and then select the wire that is needed.</li>
            <li>To access the command prompt on one of the PCs you must click on the PC, go to the desktop, and click on the command prompt.</li>
        </ul>
        <h1>Lab 2-2</h1>
        <ul>
            <li>Summary: In this lab, we used a Command prompt to ping different IP addresses and looked at those ping requests in Wireshark to find the MAC address of the Source and Destination for both request and reply.</li>
            <li>A MAC address is the unique identifier for a device connected to a network and a 12-digit hexadecimal number is the identifier.</li>
            <li>You can find the MAC address of your device by typing in ipconfig /all or the corresponding command on other systems in the command prompt or by finding it in the system settings. For another device, you can ping the device while Wireshark is running to get the MAC address.</li>
            <li>Wireshark is an application that analyzes network packets and is used by opening the application and pressing the blue fin to start recording and analyzing the packet traffic and then can be stopped to look at the packets in detail.</li>
            <li>To find a particular protocol, you can type the protocol in the search bar and press enter to filter the packets to the desired protocol.</li>
        </ul>
        <h1>Lab 3-1</h1>
        <ul>
            <li>Summary: In this lab, I learned how to clear ARP caches and view ARP packets that Wireshark captured in Kali.</li>
            <li>We used the command IP -s -s neigh flush all to clear all the ARP caches in the VM. The other command that works on older Kali systems is arp -d, but this command didn't work on the version of Kali I was using.</li>
            <li>I also learned through this lab and previous labs that packets that are from a different location that isn't in the network or switches don't show their MAC address in Wireshark. The default gateway is the recorded MAC address because the packet has to travel through the default gateway to reach the PC. But if the packets are coming from other systems on the network, I'm able to see their MAC address.</li>
        </ul>
        <h1>Lab 3-2</h1>
        <ul>
            <li>Summary: In this lab, I learned how to view and read ICMP packets in Wireshark.</li>
            <li>ARP stands for Address Resolution Protocol which is a protocol that connects MAC addresses in a LAN.</li>
            <li>To capture a packet, start the capture on wireshark through the ethernet, and then packets will start to flood in. ARP and ICMP packets can be seen when there is either a ping or a broadcast.</li>
        </ul>
        <h1>Lab 4-1</h1>
        <ul>
            <li>Summary: In this lab, we learned the basics of CISCO Packet Tracer using switches and computers and I learned the simple design of a layer 2 connection.</li>
            <li>In CISCO Packet Tracer, IP addresses and subnet masks must be input manually.</li>
            <li>The switch will record the MAC addresses, the type of connection, and which port the systems are connected to the switch.</li>
        </ul>
        <h1>Lab 4-2</h1>
        <ul>
            <li>Summary: In this lab, I used a multilayer switch instead of the normal switch used in the previous lab and learned how to use the simulation mode within CISCO.</li>
            <li>To set gateway addresses, you must click on a PC, go to the config tab, go to settings, and type in the desired gateway address.</li>
            <li>To set IP addresses and subnet masks, you click on the PC, go to the config tab, and go to fastethernet0 on the side to input the IP address and the subnet mask.</li>
            <li>To enter simulation mode, you click on the stopwatch in the lower right-hand corner of the window and it will say simulation. This will allow you to preview the packets that are traversing through the network that you created.</li>
            <li>In simulation mode, you can click on the filter button and it will bring up a list of protocols that you can deselect and select so you can view the desired packets.</li>
        </ul>
        <h1>Lab 4-3</h1>
        <ul>
            <li>Summary: In this lab, I used two new components, a router and a server, to get a better understanding of packets traversing through a network and how the implementation of the two new components affects the type and number of packets that traverse through the network.</li>
            <li>As described above, simulation mode can be used to see how packets travel and the packets can be filtered using the filter button to see the desired packets. You can also view the source and destination of the packets by clicking on the packet in the simulation window.</li>
            <li>To save the configurations on a router, you go to the config tab in the router and click save NVRAM. You can check to make sure that it is saved by going to the physical tab and clicking the power button on the router to turn it off. Then click it again to power it on and click the fast forward button to confirm that the connection is still good.</li>
            <li>After configuring a router, go to the FastEthernet adapters and make sure to turn them on.</li>
            <li>Always filter the simulation packets for what you are looking for otherwise it's like searching through a pile of 100 papers for the right document you need.</li>
        </ul>
        <h1>Lab 5-1</h1>
        <ul>
            <li>Summary: In this lab, we had to use our prior knowledge and experience for the most part to setup a router with three networks and following that, use a sniffer to see packets that pass through it.</li>
            <li>Connecting a PC to a router requires a copper cross-over cable to connect. The IPv4 address in the router is going to be the same as the default gateway for the PCs.</li>
            <li>The sniffer needs a copper cross-over wire to connect to a switch or hub, but a copper straight-through wire will be needed to connect to a router. The sniffer can pick up packets traveling through the connection that the sniffer is a part of.</li>
            <li>Each connection going off the router is its own network. Each one needs a different gateway address. Similar to 192.168.1.1 and 192.168.2.1.</li>
        </ul>
        <h1>Lab 7.1</h1>
        <ul>
            <li>For deliverable 1, I had an issue determining the network addresses. My issue revolved around how to assign the network address but after the class on Monday, March 18th. I kinda figured it out. Using the increments for the specific subnet mask made it easier. The subnet mask is based on the CIDR and the last value in the subnet mask is the increment. For example, 255.255.248.0, or 11111111.11111111.11111000.00000000, is /21. The last available bit value is 8, so the increment is 8 and is what is started with for /21.</li>
            <li>Deliverable-2/3 comprised of Cisco Packet Tracer where we connected two routers and communicated between routers.</li>
            <li>My issue with deliverable-2/3 was primarily a result of my incompetence in deliverable-1. I messed up my subnet table and had to fix it. I also ran into mis-input mistakes where I had a typo in the IP address. To find my mistake, I pinged all the PC's in the subnet to see where the mistake was. I found that the mistake was in the IP address and corrected it. After correcting the IP address, I was able to ping to and from the device without any errors.</li>
            <li>The connections between routers is a subnet of a network. So, if there were 3 subnets connected to 1 router and another 4 to another, there would be a total of 8 when the two routers are connected.</li>
            <li>To connect 2 or more routers, the serial NIM port needs to be used.</li>
            <li><img alt="image" src="https://github.com/SlushierPuma7/School-Notes/assets/139382723/983680a3-19a0-4f93-8991-80da9d9610c5"></li>
            <li>The above image is an example of a subnet table that uses increments to make a network. The image below is the network that was created using the table.</li>
            <li><img alt="image" src="https://github.com/SlushierPuma7/School-Notes/assets/139382723/75e5fc36-5733-4bf7-9aa1-a471ddd78ce3"></li>
        </ul>
        <h1>Lab 9.1</h1>
        <ul>
            <li>For this lab, we used static routing to set up a network with 3 routers.</li>
            <li>Tip: use the circles and squares to identify where the networks are and type the network ID in the area.</li>
            <li>Enable command: The enable command allows you to enter the privilege exec mode.</li>
            <li>Configure terminal command: This command allows users to enter the IP configuration section.</li>
            <li>IP route command: This command is used for static routing to let other computers know where certain networks are. Format: IP route (Network IP) (Subnet mask) (what router port to go through).</li>
            <li>Note to self: Refer to lab google doc for image of network.</li>
        </ul>
        <h1>Lab 10-1</h1>
        <ul>
            <li>Summary: In this lab, I learned how to use RIP in Cisco Packet Tracer.</li>
            <li>To get to router rip configuration in CLI; Command enable, config t, router rip, version 2. After getting to the Router RIP configuration, put in the connecting networks using network [network address].</li>
            <li>To see the details of RIP packets, the simulation mode can be activated and RIPv2 packets can be seen in there.</li>
            <li>I had no issues with the lab.</li>
        </ul>
        <h1>Lab 10-2</h1>
        <ul>
            <li>Summary: In this lab, we used a CISCO IOS to get a basic understanding of how to set up a router.</li>
            <li>The Windows tool PUTTY was used and the connection type serial(COM#). A USB/serial console cable was used to connect to the router.</li>
            <li>The command "?" will list all the commands available in whatever mode you are in.</li>
            <li>The serial can be found in device manager under ports. </li>
            <li>To auto-complete commands, the tab key can auto-complete the command with enough information.</li>
            <li>To view the configurations made to the router, the command "show running-config" or "show run" for short views the configuration.</li>
            <li>Command "enable" enters privileged mode.</li>
            <li>"interface FastEthernet x/x" command is used to configure a specific port</li>
            <li>command "IP address [desired IP] [subnet mask]" is used to assign an IP address for that port.</li>
            <li>To remove configurations, type "no" before the configuration command to remove it.</li>
            <li>"copy running-config startup-config" command is used to save the running configuration; or "copy run start" for short.</li>
            <li>command "reload" is the restart command</li>
            <li>If you want to erase the changes made, the command "erase" will erase everything.</li>
            <li>Me and my partner had to try multiple machines before we found one that worked.</li>
            <li>Me and my partner forgot a screenshot and had to restart and get back up to the point the screenshot was at to complete the lab.</li>
        </ul>
        <h1>Lab 11-1</h1>
        <ul>
            <li>Summay: I set up a VLAN using 3 subnets with 1 router, 3 switches, and 9 computers.</li>
            <li>To set up a VLAN, go into a switch, go to config, VLAN, and add a number and a name. Connect the PCs to the switch and assign a VLAN to each port on the switch. With multiple switches or a switch to a router, the port will have to be switched from access to trunk.</li>
            <li>command "switchport mode [mode that you want to enter]" switches what mode the port is in. [ Access and Trunk] For Trunk, you need to specify an encapsulation type, like dot1q.</li>
            <li>The actual code can be seen in NET-150 notes under CISCO Packet Tracer Code.</li>
        </ul>
        <h1>Lab 11-2</h1>
        <ul>
            <li>Summary: In this lab, I connected the router and the 3rd switch to establish a connection between VLANs.</li>
            <li>If native is assigned to a VLAN, you must remove encapsulation by using "no encapsulation dotlQ # native.</li>
            <li>You must input the VLANs into the router as it was done on the switch/es.</li>
        </ul>
        <h1>Lab 12-1</h1>
        <ul>
            <li>Summary: In this Lab, we learned how to use DHCP protocol to set up a wireless network.</li>
            <li>With a Wireless router, go to GUI to set up the Internet and Network. For this lab, we used a static connection type to assign the IP address, subnet mask, and default gateway. DHCP protocol was enabled for the Network and IP address and subnet mask was all that needed to be set up.</li>
            <li>In the Laptops, going to Desktop and PC Wireless is where you can configure the wireless connection. Depending on whether or not SSID Broadcasting is enabled or not in basic wireless settings on the wireless router, will determine how to setup the connection on the laptop. With it enabled, the network would appear in the connect tab of PC Wireless, otherwise, you have to go to the profile tab and create a profile, go to advanced setup, and manually put in the information to connect.</li>
            <li>There were 2 issues I had with the lab; One was messing up the SSID name and the second was not realizing the ports on the router weren't on. For the first issue, I had to go in and reanalyze the SSID name to see if there was a typo, there was, so I retyped it to be correct. The second issue I spend a good 10-15 minutes looking for why they weren't connecting when I noticed the port wasn't turned on.</li>
        </ul>
        <h1>Lab 12-2</h1>
        <ul>
            <li>Summary: In this lab, we left the SSID broadcast on and switched it off closer to the end of the lab.</li>
            <li>This lab follows the same as the above besides the fact that IP address information and DHCP protocol information were already inputted. All I did was set up the wireless router and connect to Laptops by going to the connect tab and putting in the passphrase to connect.</li>
            <li>Make sure the SSID name and the passphrase are the same when connecting a laptop to the wireless network.</li>
        </ul>
    </body>
</html>
