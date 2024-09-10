Kalvin Zachhuber
Professor Paligu
SEC-335
9-10-2024

In this section of my Wiki I will be inserting any useful links, explanations / descriptions, or uses for nmap / operators that may help in the future. 

This [Link](https://nmap.org/book/man-briefoptions.html) provides many of the different options used in command line nmap scans, with sorting to different scans, timing, and other ways they affect the scans. It is useful as it is sorted very neatly, but does not provide much definition on what each operator does to the scan.

This [Link](https://www.stationx.net/nmap-cheat-sheet/), similar to the last one, provides a well organized list of the operators, but with much more in depth description, however it is not as quick of a read as the first link. 

In terms of operators I have found we have used so far, they are listed below (AI DESCRIPTIONS USED FOR THOROUGHNESS): 

**-A:** The -A option in Nmap is an aggressive scan option. When you use nmap -A, it enables several advanced scanning features that provide more detailed information about the target. Specifically, -A does the following:

OS Detection: Attempts to determine the operating system of the target machine.
Version Detection: Determines the versions of the services running on open ports.
Script Scanning: Runs a set of Nmap Scripting Engine (NSE) scripts against the target. These scripts can perform various tasks, such as detecting vulnerabilities, gathering more information, etc.
Traceroute: Tries to determine the path packets take to reach the target.
While this option gives a lot of information, it's also more intrusive and can take longer to complete than a basic scan. Additionally, some network administrators might consider such a scan to be aggressive or even hostile.

**-sV:** The -sV option in Nmap is used for version detection. When you use nmap -sV, Nmap attempts to determine the version of the services running on the open ports it detects. This includes identifying the software name, version number, and potentially other details like the service's protocol or underlying operating system.

Here's what happens when you run nmap -sV:

Service Version Probes: Nmap sends specific probes to open ports and analyzes the responses. It compares these responses to a database of known service signatures to identify the version of the service running on that port.

Fallback Detection: If Nmap doesn't find an exact match in its database, it will attempt to make an educated guess about the service based on the responses it receives.

Using -sV is useful when you want to gather detailed information about the services on a target system, such as knowing not just that a port is open, but also what software is running and what version it is. This information is critical for vulnerability assessments, as certain vulnerabilities are specific to particular versions of software.

**-sC:** The -sC option in Nmap enables the Nmap Scripting Engine (NSE) scripts that are considered to be part of the "default" script set. This set of scripts is designed to perform a variety of common tasks that are generally useful during a network scan.

When you use nmap -sC, Nmap will:

Run Default NSE Scripts: These scripts cover a broad range of functions, including:
Gathering additional information about the target (e.g., service banners).
Checking for basic vulnerabilities.
Testing for common misconfigurations.
Collecting general information like DNS names, HTTP titles, and more.
The -sC option is often used in combination with other scan options like -sV to both detect service versions and gather additional information about those services using NSE scripts.

In summary, -sC triggers the execution of the default set of NSE scripts, which provides more detailed and contextual information about the target.

**--traceroute:** The --traceroute option in Nmap enables a traceroute after the scanning process is complete. Traceroute is a network diagnostic tool that traces the path packets take from the scanning machine to the target machine, showing each hop along the route and the time it takes to travel between these hops.

When you use nmap --traceroute, here's what happens:

Path Tracing: Nmap will attempt to identify the network path between your scanning machine and the target by sending packets with incrementally increasing Time-to-Live (TTL) values. This allows Nmap to discover each hop (router or gateway) that the packets pass through.

Hop Information: For each hop, Nmap records the IP address of the router, the latency (time taken to reach that hop), and potentially other details such as the hostnames if they can be resolved.

Combining with Other Scans: The --traceroute option is often combined with other scanning options (like -A, -sC, or -sV) to provide a more complete picture of the network environment. After completing the port scan and other checks, Nmap will automatically perform the traceroute and append the results to the output.

Using --traceroute is useful for network diagnostics, understanding network topology, and identifying potential points of congestion or filtering in the network path.

**-p:** The -p option in Nmap is used to specify the ports you want to scan. By default, Nmap scans the 1,000 most commonly used ports, but with the -p option, you can customize this to scan specific ports or a range of ports.

Usage of -p:

Single Port:

nmap -p 80 <target>
Scans only port 80 on the target.

Multiple Ports:

nmap -p 22,80,443 <target>
Scans ports 22, 80, and 443 on the target.

Port Range:

nmap -p 1-100 <target>
Scans all ports from 1 to 100 on the target.

All Ports:

nmap -p- <target>
Scans all 65,535 ports (from 1 to 65,535) on the target.

Combining:

nmap -p 22,80,443,8000-9000 <target>
Scans ports 22, 80, 443, and the range from 8000 to 9000.

Examples of -p in action:

Scanning Specific Ports:

nmap -p 22,80,443 example.com: Scans only ports 22, 80, and 443 on the host example.com.

Scanning a Range of Ports:

nmap -p 1000-2000 example.com: Scans all ports between 1000 and 2000 on example.com.

Scanning All Ports:

nmap -p- example.com: Scans all 65,535 ports on example.com.


The -p option is particularly useful when you know which ports you want to target or when you want to perform a comprehensive scan of all possible ports on a system.







