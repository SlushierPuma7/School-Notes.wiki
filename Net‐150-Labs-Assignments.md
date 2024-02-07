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
    </body>
</html>
