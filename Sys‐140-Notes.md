<html>
    <body>
        <h1>SYS-140 System Fundamentals</h1>
        <p><b>Data Types and Representation</b></p>
        <h1><b>Binary to Decimal</b></h1>
        <ul>
            <li>Binary is the computing language for computers/machines and can be used in a numerical format as 2^n starting at 0 and going 
            in sequential order from right to left, like a manga.</li>
        </ul>
        <h1><b>Videos(Reading)</b></h1>
        <ul>
            <li>Base 10 is a decimal radix using digits from 0-9.</li>
            <li>Base 2 is binary radix using digits from 0-1.</li>
            <li>Base 8 is an octal radix using digits from 0-7.</li>
            <li>Base 16 is a hexadecimal radix using digits from 0-9 and characters A, B, C, D, E, F.</li>
            <li>Java and C use either 0x or 0X, caps don't matter and if something is lowercase, it's the same as the uppercase version of 
            it.</li>
            <li>Most computers have switched over from a 32-bit to a 64-bit pattern.</li>
            <li>The rightmost bit is the least significant bit and the leftmost bit is the most significant bit.</li>
            <li>Computer programs use both negative and positive numbers.</li>
            <li>The most significant bit has a negative weight meaning if there is a 1 in the most significant bit, known as the sign bit, 
            the value is going to be negative.</li>
            <li>So, when the sign bit is 1, the value will be negative; when it's 0, the value will be positive.</li>
        </ul>
        <h1><b>Processors</b></h1>
        <ul>
            <li>Processor is also called Central Processing Unit(CPU) or Microprocessor.</li>
            <li>Processor speed measured in Gigahertz.</li>
            <li>Cache: A cache is a high-speed memory storage inside the processor that temporarily holds calculations, data, or 
            instructions</li>
            <li>Clocking: The speed of the processor is measured in Gigahertz.</li>
            <li>ALU: Preforms all Arithmetic and Logical Operations</li>
            <li>Busses: The term busses is used to describe the electronic line that runs throughout the CPU and outside of it. For the 
            buses inside the CPU, they are called internal data buses. When the CPU is trying to communicate with devices in the real world, 
            it uses the external data bus.</li>
            <li>Pipelines: The act of storing and prioritizing computer instructions and performing an instruction in multiple steps.</li>
            <li>Graphics Processing Unit (GPU): a processor designed to increase the speed of graphics rendering.<l/i>
            <li>Processor Cooling: reduces the heat build-up in the CPU and/or cools the CPU to a lower temperature.</li>
            <li>Chipsets: Allows certain features on the computer. It controls Motherboard memory, type of RAM, and motherboard 
            compatibility.</li>
        </ul>
        <h1><b>Data Types and Representation</b></h1>
        <ul>
            <li>ASCII: requires seven bits for each character.</li>
            <li>EBCDIC: 8-bit coding system that has 4 zone bits. EBCDIC stands for Extended Binary Coded Decimal Interchange Code.</li>
            <li>Data isn't deleted, just overwritten. When you hit delete, it's just removed from the storage system. If you want to get it back, you have to stop the disk and search for it.</li>
        </ul>
        <h1><b>CPU Processors</b></h1>
        <ul>
            <li>The clock sends out pulses to tell each program how fast it can run</li>
            <li>Limit the pulses to prevent overheating.</li>
            <li>More frequency means faster transferring,</li>
            <li>The limit is heat for the clock.</li>
            <li>CPU cooling is the hardest part.</li>
            <li>
<img width="185" alt="Screenshot 2023-09-11 at 1 10 55 PM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/348bea4b-c5a5-48a0-bdab-90253969488e">
            </li>
            <li>There are 5 steps to the clock cycle: Instruction Fetch, Instruction Decode, Opened Fetch, Execute, and Store.</li>
            <li>
<img width="618" alt="Screenshot 2023-09-11 at 1 16 41 PM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/d6b216bb-5244-46be-8f51-ccff4ef8bc49">
            </li>
            <li>As you go up, the faster it gets. The computer is guessing what information is going to be used and moves information throughout L1, L2, and L3.</li>
            <li>Registers are high-speed storage space within the processor. It can temporarily hold data as instructions are decoded and executed.</li>
            <li>Operations are done at separate times. It runs so quickly that we believe that it is all happening at the same time, but in reality, it's spending very minimal milliseconds on each process.</li>
            <li>Flags help us to understand the situation and track.</li>
            <li></li>
        </ul>
        <h1><b>Memory</b></h1>
        <ul>
            <li>There are two main types of memory, random-Access Memory(RAM) and Read-Only Memory(ROM).</li>
            <li>Ram is found on adapters, it can be changed, it's volatile( data leaves when there is no power), holds running applications, it's found on the motherboard, and stores part of the running OS.</li>
            <li>ROM is also found on adapters, but it can't be changed and it retains data even when there is no power.</li>
            <li>There are two major types of RAM, Dynamic RAM(DRAM) and Static RAM(SRAM).</li>
            <li>DRAM is cheaper than SRAM, but it's slower. DRAM has a refresh, the refresh is one of the reasons why DRAM is slower. Dram also leaks out information over time  and the information, 1's and 0's, are overwritten periodically to the memory chip by the refresh process.</li>
            <li> Most memory on the motherboard is DRAM, but a tiny amount of SRAM can be located in the processor, outside, in the process or house, and sometimes on the motherboard.</li>
            <li>SRAM is also known as cache memory.</li>
            <li>Memory physical packaging has evolved from a Dual In-line Package(DIP) and was used for DRAM on the oldest motherboards. Single In-line Memory Module(SIMM) is what came next. Next came the Dual In-line Memory Module(DIMM) which is what is still used today. It has 168, 184, 240, or 288 pins.</li>
            <li>
<img width="585" alt="Screenshot 2023-09-13 at 10 49 52 AM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/b3b72bc8-c228-4264-90e7-76dad83ff13d">
            </li>
            <li>The chipset determines if a motherboard supports faster memory chips.</li>
            <li>DDR#-n: n/2 = front side bus</li>
            <li>PC#-n: n = theoretical bandwidth of the memory chip in MB/s.</li>
            <li>
<img width="690" alt="Screenshot 2023-09-13 at 11 15 39 AM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/ceb05e09-ba71-43f6-b1b8-95828ee630db">
            </li>
            <li>Virtual Memory: method of using a hard drive space as if it were RAM. allows for larger applications to run and run multiple applications simultaneously.</li>
            <li>Swap File: block of hard drive space that is used like RAM by applications</li>
            <li>Pages: memory spaces divided into 4KB blocks of memory</li>
            <li>Task manager is used to monitor memory usage. Task Manager has graphs that visually demonstrate the CPU and memory usage.</li>
            <li>In use: Amount of memory currently being used</li>
            <li>Modified: Memory that holds data that must be written to the drive before the memory location can be used by something else.</li>
            <li>Standby: Amount of memory that is cached and currently is not being used.</li>
            <li>Free: Available memory to be used.</li>
            <li>Flash Memory: type of nonvolatile, solid-state memory that continues to hold data even when the computer is turned off.</li>
        </ul>
        <h1><b>Storage</b></h1>
        <ul>
            <li>Hard drives store more data than flash drives and move data quicker than tape drives.</li>
            <li>Hard drives can be placed in external enclosures and connected using a variety of ports.</li>
            <li>Old SSDs use DRAM and newer SSDs use nonvolatile flash memory.</li>
            <li>Write Amplification: the minimum amount of memory storage space affected by a write request.</li>
            <li>Wear leveling: a technique used to erase and write data using all of the memory blocks instead of the same memory block repeatedly.</li>
            <li>NAND Flask Memory: retains data even when the device is powered off</li>
            <li>SLCs store 1 bit in every block and are superior to MLCs, but more expensive. MLCs store more than 1 bit per block and are slower than SLCs.</li>
            <li>Two major hard drive interfaces: integrated drive electronics(IDE) or enhanced IDE(EIDE) and Small computer system interface(SCSI).</li>
            <li>Parallel ATA(or IDE)(PATA) can only support two devices. Serial ATA(SATA): point-to-point bus that only supports a single connection back to a controller.</li>
            <li>Cluster: the smallest amount of space reserved for one file and is made up of a specific number of sectors.</li>
            <li>Cylinder: On a stack of hard drive platters, the same numeric concentric tracks of all platters.</li>
            <li>Sector: the smallest amount of storage space on a disk or platter, holding 512 bytes of data.</li>
            <li>Drive Array: the use of two or more hard drives configured for speed, redundancy, or both.</li>
        </ul>
        <h1><b>Secondary Storage</b></h1>
        <ul>
            <li>Hard drive Interface: IDE(basically gone), SATA(Popular), M2(New) (SCSI(Servers)</li>
            <li>Hard drive Internals: Lots of internal parts, Magnetic head reads disk, Each part in the ring it a tract and every section within it is a sector. Problem is that it requires time because the disk is moving and the head is moving.</li>
            <li>Limitations: Speed and space is limited. Solution is to use more disks.</li>
        </ul>
        <h1><b>Computer Design and Troubleshooting</b></h1>
        <ul>
            <li>CAD and Cam design workstations tend to include powerful multi core processors, Maximum system RAM, High-end video cards with maximum video RAM and graphics processing unit(GPU), Large display or dual display, Large capacity hard drives and an SSD, Possible peripherals include digital tablets, scanners, plotters, and 3d printers, and Quality mouse or input device.</li>
            <li>Gaming PCs tend to include Powerful multi-core processors, High-end video cards with maximum video RAM and specialized GPU, High-definition sound card and speakers, High-end system cooling, Large amount of RAM, Large display or dual displays, Quality mouse, and possible gaming console.</li>
            <li>An audio or video workstation would include specialized video card with maximum video RAM and GPU, Specialized audio card and speakers, very fast and large capacity hard drive, Dual monitors, powerful multi-core processors, Large amount of system RAM, Quality Mouse, Possible digital tablet or scanner.</li>
            <li>A virtualization workstation is a workstation that uses either uses at least one operating system in its VM or uses hardware and software for VMs. They could include Maximum CPU Cores, Maximum RAM, Multiple, fast, large capacity hard drives, possible SSDs, and possible network-attached storage for increased storage space that can be shared with other devices.</li>
            <li>A thin client workstation tends to be devices like desktops or laptop that has displays that are cheap.</li>
            <li>A thick client computer tends to be the more common desktops and laptops that are more pricey.</li>
            <li>The boot process for troubleshooting includes checking to see if the power supply sends a power good signal, The CPU looks in BIOS for software, The CPU executes POST from BIOS, system resources are retrieved from nonvolatile RAM and assigned to ports, devices, and adapters, video is initialized and cursor appears, POST continues to check hardware and error messages and/or codes can now appear on the display, Based on the boot order configuration in system setup, the system checks for an operating system from the specific devices, and From the first device found that contains an operating system, the operating system loads.</li>
            <li>Test the theory to determine cause, Establish a plan of action and implement the solution, verify full system functionality and implement preventive measures, and Document findings, Actions, and Outcomes and provide feedback.</li>
<img width="645" alt="Screenshot 2023-09-30 at 7 12 42 PM" src="https://github.com/SlushierPuma7/skills-introduction-to-github/assets/139382723/e50fe5cb-f23f-4934-8589-4d5b24a7867c">
        </ul>
        <h1><b>System Utilities</b></h1>
        <ul>
            <li>We need system Utilities to maintain the computer because a lot of tasks are running simultaneously. </li>
            <li>We need tools to do and find out stuff and if you combine tools with automation, it becomes quite powerful.</li>
        </ul>
        <h1><b>Network</b></h1>
        <ul>
            <li> Champlain College uses both a MAN and WAN Network connection. The MAN is being said because multiple building connect to the same Wi-Fi on a college campus, and each building has its own LAN which makes up a MAN. There is also a Champlain Wi-fi connection at the Leahy center which would make it a WAN because it is a connection over a wide geographical area.</li>
            <li>The OSI model is better at describing a network because it is more generic and is a step by step process that is easier to follow and understand. The OSI is a more comprehensive network framework. It also is easier to find difficulties within because you would only have to look at the specific layer that there was an issue. The TCP/IP protocol is useful for addressing specific communication problems. It is mostly about end-to-end data communication focusing on the "specifics on how data should be transmitted, addressed packetized, routed, and ultimately received." (https://www.itbriefcase.net/tcpip-vs-osi-which-is-the-better-network-communication-model)</li>
            <li>The good thing about the Class A network id would be the amount of devices and computers that would be capable of being on the network. A class A network Id can have 16,777,214 host addresses meaning that is the number of devices that can be connected as every device has a host address. The only thing I see that could be a disadvantage would be that a Class A network is meant for massive corporations and Champlain is a smaller College that doesn't have need for the huge amount of host names and unique ip addresses that come with it.</li>
            <li>If there is an issue with connectivity, you can use the ping command to test to see of there is communication between the host computer and the server. You can also test by pinging another server to determine where the issue lies. Another thing that you could is that you could use the command tracert to display the path of a packet and it could be used to determine where the issue went wrong. Following the OSI model to determine which layer there is an issue would also be smart. As you are going through with the methods above. You can start checking off levels where there isn't an issue. If there is a DNS problem, where the site can't be reached by name, but by IP address, you can use the command nslookup (www.###.###) to determine the ip address.</li>
        </ul>
        <h1><b>Scripting</b></h1>
        <ul>
            <li>Scripting is a series of written instructions and commands that a computer executes in a sequential manner. Scripts are used in a variety of areas, such as web development, system administration, data analysis, and game development. Scripting is a highly used form of coding because of its flexibility, readability, and wide range of applications. Applications such as Linux, command prompt, terminal, and other operating systems are often used for automation, processing data, and building applications.
There are a variety of ways where scripting can be put into use. You can use a process of setting commands in a text file or creating a text file using “nano” and then using the command “bash” on those text files with commands to execute all of the commands in sequential order. Another way to script is to download files consisting of scripts or search how to make them yourself. Processing data, another use for scripting, allows for the user to process their computer inputs and outputs, find errors, manage files, and easily find details about the computer and operating system.</li>
        </ul>
        <h1><b>Client Server Architecture</b></h1>
        <ol>
            <li>Client-server architecture is a computing model that divides the functions of a computer program or application into two distinct roles: the client and the server. These roles represent the relationship and interaction between different devices or processes in a networked environment. The client is the device, application, or process that requests services or resources from the server and it initiates the communication by sending requests to the server. The server is a powerful computer or software that that provides services or resources in accordance to the client request.</li>
            <li>PHP and ASP are server-side scripting languages, so the code is executed on the server. The client will make a request to a web server that hosts PHP or ASP applications, and then the server will process the code and will send the results to the clients browser usually through HTML, CSS, or other client-side languages. Clients do not have direct access to ASP or PHP through a web browser because the server processes the code and sends the results as a client-side language.</li>
            <li>Javascript is a client-side scripting language, so the code is executed on the client's browser. When the user visits a website, the server will send HTML, CSS, and Javascript code to to the browser in which the browser will interpret and execute the Javascript locally on the user's machine. The client-side does have access to the Javascript through developer tools meaning the Javascript can be seen through the web browser.</li>
            <li>Client-side storage refers to the ability of the web browser to store data on the user's device rather than on the server. Cookies and IndexedDB are both used for client-side storage. Cookies are simpler and have limitations on data capacity and structure. IndexedDB, on the other hand, is more powerful, supports larger datasets, and is suitable for applications with more complex storage requirements.</li>
        </ol>
    </body>
</html>