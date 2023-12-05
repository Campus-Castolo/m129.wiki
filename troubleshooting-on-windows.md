# Introduction
Network administrators have two focus points. The first being the configuration of a network and the troubleshooting of said network.

On this Wiki Page I'll show what tools you can use to troubleshoot a network problem.

## LAN-Analysis with Windows
If you encounter a network problem on windows Microsoft added some built-in tools with which you can troubleshoot your problem.

### Built-in Troubleshooting Tool

If you encounter a problem with the network, such as having no internet connection, you can use the built-in troubleshooting tool to diagnose and potentially resolve the issue. Follow these steps:

1. **Access the Troubleshooting Tool:**
   - Right-click on the internet connection button located on the taskbar.

2. **Initiate Troubleshooting:**
   - From the context menu, select the option that corresponds to troubleshooting or diagnosing network problems. This may be labeled as "Troubleshoot problems" or a similar phrase.

3. **Follow the On-Screen Instructions:**
   - The troubleshooting tool will now run a series of diagnostic tests to identify and address the network issue. Follow any on-screen instructions provided during this process.

4. **Review the Troubleshooting Report:**
   - Once the tool completes its analysis, it will present a report detailing any problems found and the actions taken to resolve them. Examine the report to understand the nature of the issue.

5. **Apply Recommended Fixes:**
   - If the troubleshooting tool identifies specific solutions, apply the recommended fixes as prompted. This may involve resetting network configurations, restarting the router, or other actions.

6. **Recheck Internet Connection:**
   - After applying the suggested fixes, check your internet connection again to verify whether the issue has been resolved. Ensure that you now have a stable and functioning connection.

7. **Additional Steps if Necessary:**
   - If the problem persists, the troubleshooting tool may provide further suggestions or direct you to advanced settings. Follow any additional steps or recommendations to address the issue.

8. **Seek Additional Assistance:**
   - If the troubleshooting tool does not resolve the problem, consider seeking help from your network administrator, internet service provider (ISP), or technical support. Provide them with the details of the troubleshooting report for more targeted assistance.

By using the built-in troubleshooting tool, you can efficiently diagnose and troubleshoot network issues, minimizing downtime and ensuring a reliable internet connection.

### Ping

An equally simple and effective tool is the "ping" command. With it, you can quickly determine whether the TCP/IP connections in your network are functioning. Pinging the loopback address 127.0.0.1 checks if TCP/IP is correctly installed on the local computer.

When you subsequently ping the computer with its own IP address, you can also check if the network card is operating correctly. If responses from the gateway and other subnet stations occur without significant delay, everything should be in order at this level as well. The ping command also allows you to quickly identify issues with name resolution: If pinging the IP address of a computer works but pinging its host name does not, it's likely that name resolution is faulty.

If the pings you perform show packet loss in the LAN or if response times consistently remain in the double-digit millisecond range, there may be a hardware issue with a cable, network card, or switch.

### Route

The ``route print`` command displays the IP routing table of the respective host. You can modify it using ``route add`` and ``route delete.`` The option ``-p`` saves new routes permanently, while ``-f`` deletes all gateway entries from the table. You can modify existing routes with the ``change`` command.

### trace-rt

Okay!

"With `tracert`, you get a list of all routers that are on the path between your computer and the specified destination address. However, only the routers that do not discard packets with expired TTL values are listed. Additionally, `tracert` only works if ICMP filters are deactivated on the involved routers and firewalls."

### pathping
The intriguing route-tracing tool, `pathping`, essentially combines the functions of `ping` and `tracert`, providing additional information. The tool sends test packets to each router on the way to the specified destination over a defined period. These packets are then sent back by each router, allowing `pathping` to determine where in the transmission path packets have been lost. This makes it possible, for example, to identify an overloaded router.

### arp
To detect errors in name resolution between MAC and IP addresses, the `arp` command is useful. It displays the entries in the arp cache and allows you to modify them. With `arp -a`, you obtain the MAC addresses of the recently addressed network resources. Your own MAC address can be determined either by using `getmac` or by entering `ipconfig /all`.

### ipconfig
The `ipconfig` tool, in addition to outputting network configuration parameters, provides several other useful options for resolving network issues: `/flushdns` clears the DNS name cache; `/registerdns` renews all DHCP leases and re-registers DNS names; `/displaydns` shows all entries present in the DNS resolver cache.

### netstat
The `netstat` tool provides protocol statistics and lists current TCP/IP connections. `netstat -a` shows all connections and their associated ports. You can obtain the content of the routing table with `netstat -r` and protocol statistics with `netstat -s`.

### nslookup
For troubleshooting DNS problems, such as name resolution for hosts, `nslookup` is the right tool. It provides, among other things, the IP address associated with a particular host. To check the DNS configuration, numerous additional command options are available. You can activate the debug mode by using `set debug` or `set d2`, providing a more detailed analysis.

### nbtstat
On the other hand, the `nbtstat` tool is suitable for troubleshooting issues with the resolution of NetBIOS names to IP addresses. With this tool, you can remove or correct faulty entries. `nbtstat -c` shows the mapping of NetBIOS names to IP addresses stored in the name cache. `nbtstat -R` empties the name cache and reloads all \#PRE entries from the LMHOSTS file.