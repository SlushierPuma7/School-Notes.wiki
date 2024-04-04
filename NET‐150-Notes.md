<html>
    <body>
        <p>This page will include the notes for the NET-150 course.</p>
        <h1>CISCO Packet Tracer code</h1>
        <ul>
            <li>Command "enable" enters privileged mode.</li>
            <li>Command "config t" enters config mode.</li>
            <li>Command "interface fasterthernet x/x" enters config mode for a fasterthernet port.</li>
            <li>command "switchport mode [mode that you want to enter]" switches what mode the port is in. [
Access and Trunk] For Trunk, you need to specify an encapsulation type, like dot1q.</li>
            <li>command "exit" exits the current configuration mode you are in.</li>
            <li>command "reload" restarts a router.</li>
            <li>command "no" before another configuration command to remove the configuration.</li>
            <li>command "erase" to erase all configurations on a router.</li>
            <li>command "show run" shows the configuration table.</li>
            <li>command "ip address [desired ip] [subnet mask]" to assign an IP address.</li>
            <li>command "router rip" to enable router configuration </li>
            <li>command "vlan #" to make a new VLAN</li>
            <li>command "name xxx" to name the VLAN</li>
            <li>command "switchport access vlan #" to assign a VLAN to a port.</li>
            <li>command "interface range 'ethernet' '1/0/1-5'" sets up a range of ports to be assigned. The '' indicates examples that were used. these can be changed depending on the name of the port</li>
            <li>To setup a sub-interface, you add a ".#" to the end of "interface ethernet x/x/x.#." Next, you do encapsulation, then ip address, and repeat.</li>
        </ul>
    </body>
</html>