# Network Tools List

**English** | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh-CN.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

A practical catalog of network diagnostic, scanning, packet-capture, DNS, monitoring, visibility, and performance tools, with platform support called out explicitly.

The goal is not to install everything. The goal is to know which measurement answers which question, what platform it really supports, and when the result can mislead you.

## How to read the platform columns

- **Yes** means a native or well-supported implementation is available.
- **Built in** means the operating system normally includes it, though package names and flags can still differ.
- **Limited** means partial functionality, older ports, third-party builds, or meaningful caveats.
- **WSL** means the practical Windows path is Windows Subsystem for Linux rather than a native Windows executable.
- Commands and tools can behave differently across implementations even when the command name is identical.

## Contents

- [Reachability and path diagnostics (11)](#reachability-and-path-diagnostics)
- [Discovery and port scanning (11)](#discovery-and-port-scanning)
- [Sockets, services, and manual connectivity (11)](#sockets-services-and-manual-connectivity)
- [Packet capture and protocol analysis (12)](#packet-capture-and-protocol-analysis)
- [DNS inspection and troubleshooting (13)](#dns-inspection-and-troubleshooting)
- [Monitoring platforms and alerting (12)](#monitoring-platforms-and-alerting)
- [Traffic, flow, and interface visibility (12)](#traffic-flow-and-interface-visibility)
- [Throughput, latency, and performance testing (12)](#throughput-latency-and-performance-testing)
- [TLS, HTTP, and application-layer probes (10)](#tls-http-and-application-layer-probes)
- [Diagnostic decision guide](#diagnostic-decision-guide)
- [Reliable troubleshooting recipes](#reliable-troubleshooting-recipes)
- [Monitoring stack comparison](#monitoring-stack-comparison)
- [Measurement pitfalls](#measurement-pitfalls)
- [Glossary](#glossary)
- [Contributing](#contributing)
- [License](#license)

## Reachability and path diagnostics (11)

These tools answer whether a host responds, which path packets take, and where latency or loss appears. Remember that routers often rate-limit or ignore probes, so an intermediate hop showing loss is not automatically the cause of end-to-end loss.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [ping](https://man7.org/linux/man-pages/man8/ping.8.html) | Built in | Built in | Built in | Sends ICMP echo requests and measures reachability and round-trip time. It is the first connectivity check, but a blocked ping does not prove a service is down. |
| [traceroute](https://man7.org/linux/man-pages/man8/traceroute.8.html) | Built in or package | Built in | Use tracert | Discovers the forwarding path by increasing packet TTL and observing ICMP time-exceeded responses. Probe type and filtering strongly affect the result. |
| [tracert](https://learn.microsoft.com/windows-server/administration/windows-commands/tracert) | No | No | Built in | Windows path-discovery utility using ICMP probes by default. It is useful for quick checks but less flexible than mtr or Trippy. |
| [tracepath](https://man7.org/linux/man-pages/man8/tracepath.8.html) | Built in or iputils package | Limited availability | No | Discovers a path and estimates path MTU without requiring raw-socket privileges on many Linux systems. It is simpler than traceroute and intentionally less configurable. |
| [mtr](https://github.com/traviscross/mtr) | Yes | Yes | WSL or Cygwin | Combines traceroute and ping in a continuously updating per-hop view of loss and latency. There is no first-class native Windows build; WSL networking can change what is measured. |
| [Trippy](https://github.com/fujiapple852/trippy) | Yes | Yes | Yes | Rust traceroute and ping TUI supporting ICMP, UDP, TCP, IPv4, IPv6, reverse DNS, ASN lookup, ECMP flow control, NAT detection, and optional GeoIP output. |
| [fping](https://github.com/schweikert/fping) | Yes | Yes | WSL or ports | Sends ICMP echo probes to many hosts in one run and reports concise reachability. Unlike ping, it is designed for scripted sweeps and round-robin target lists. |
| [hping3](https://github.com/antirez/hping) | Yes | Build or package | Limited | Crafts custom TCP, UDP, ICMP, and raw-IP probes for firewall, NAT, traceroute, and resilient-path testing. It is powerful and should be used only against authorized targets. |
| [pathping](https://learn.microsoft.com/windows-server/administration/windows-commands/pathping) | No | No | Built in | Windows utility that combines traceroute with per-hop packet-loss statistics gathered over a longer measurement period. It is slower than tracert but more diagnostic. |
| [nping](https://nmap.org/nping/) | Yes | Yes | Yes | Nmap project packet-generation and response-measurement tool supporting custom TCP, UDP, ICMP, and ARP probes. It is more flexible than ping and less interactive than a full packet crafter. |
| [WinMTR](https://github.com/White-Tiger/WinMTR) | No | No | Yes | Native Windows graphical port of the mtr concept. It is convenient on older Windows systems, but development is slow and Trippy or WSL mtr are usually better modern choices. |

Operational notes:

- Use ping for endpoint health, traceroute for path shape, and mtr or Trippy for intermittent loss over time.
- Repeat tests with TCP probes when ICMP is filtered; many networks rate-limit or block echo traffic.
- A hop that drops probes but passes traffic is common because control-plane and forwarding-plane behavior differ.
- Record the probe protocol, source interface, destination address family, and time when comparing results.

## Discovery and port scanning (11)

Discovery tools identify live hosts, open ports, exposed services, and sometimes operating-system or application details. Scan only assets you own or are explicitly authorized to test.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [Nmap](https://github.com/nmap/nmap) | Yes | Yes | Yes | Reference scanner for host discovery, TCP/UDP ports, service versions, OS inference, traceroute, and NSE scripts. Use decently scoped scans because firewall-evasion and vulnerability scripts can be intrusive. |
| [Masscan](https://github.com/robertdavidgraham/masscan) | Best support | Builds | Builds | Asynchronous Internet-scale scanner with its own TCP stack. Linux gives the best performance; Windows and macOS builds work but at much lower rates and require care with exclusions and authorization. |
| [ZMap](https://github.com/zmap/zmap) | Yes | Yes | No | Stateless single-packet scanner for Internet-wide surveys of one port or probe type. It runs on Linux, macOS, and BSD and is intentionally narrower than Nmap. |
| [ZGrab 2](https://github.com/zmap/zgrab2) | Yes | Yes | Limited | Application-layer scanner that performs structured handshakes after discovery, including HTTP, TLS, SSH, and other protocols. It complements ZMap rather than replacing it. |
| [RustScan](https://github.com/RustScan/RustScan) | Yes | Yes | Yes | Fast cross-platform scanner intended to find open ports quickly and pass them to Nmap for deeper service inspection. Actual performance depends on file-descriptor limits and target behavior. |
| [Naabu](https://github.com/projectdiscovery/naabu) | Yes | Yes | Yes | Small pipe-friendly port scanner from ProjectDiscovery supporting SYN or connect scans, rate control, and automation-oriented output. It favors speed and composability over deep fingerprinting. |
| [arp-scan](https://github.com/royhills/arp-scan) | Yes | Yes | No | Discovers devices on the local layer-2 network using ARP, including hosts that do not answer ping. It cannot cross routers because ARP is confined to the local broadcast domain. |
| [netdiscover](https://github.com/netdiscover-scanner/netdiscover) | Yes | Limited | No | Active and passive ARP reconnaissance tool for local networks. It can reveal live stations and address changes, but output quality depends on where the sensor sits in the broadcast domain. |
| [arping](https://github.com/ThomasHabets/arping) | Yes | Yes | No | Sends ARP requests to test local-layer reachability and detect duplicate or changing MAC addresses. It is useful when IP or ICMP behavior is misleading. |
| [ip neigh](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html) | Built in | No | No | Shows and manages the Linux neighbor table, including ARP and IPv6 neighbor entries. It helps validate whether a local host was actually discovered at layer 2. |
| [arp -a](https://learn.microsoft.com/windows-server/administration/windows-commands/arp) | Deprecated on Linux | Built in | Built in | Displays the local ARP cache on many operating systems. It is passive evidence of recently learned neighbors, not a scanner. |

Operational notes:

- Use ARP-based discovery on a LAN before assuming a silent host is absent.
- Use Nmap when service details matter and Masscan or ZMap only when scale justifies their operational risk.
- UDP scanning is slow and uncertain because closed, open, and filtered behaviors often look alike.
- Keep an exact scope file and exclusion list; do not rely on memory during authorized scans.

## Sockets, services, and manual connectivity (11)

These tools show which process owns a socket or let you test a service by hand. They are indispensable when a port appears open but the application protocol does not behave as expected.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [ss](https://man7.org/linux/man-pages/man8/ss.8.html) | Built in | No | No | Displays Linux socket state, listeners, established sessions, timers, process ownership, and TCP internals. It is faster and more informative than legacy netstat on Linux. |
| [netstat](https://man7.org/linux/man-pages/man8/netstat.8.html) | Deprecated but present | Built in | Built in | Shows sockets, routing tables, and interface statistics. It is useful because it is nearly universal, but Linux administrators should prefer ss and ip for new scripts. |
| [lsof -i](https://github.com/lsof-org/lsof) | Yes | Built in | No | Maps open network sockets to Unix processes and files. It is excellent for finding which process owns a connection, although containers and namespaces can complicate the answer. |
| [ncat](https://nmap.org/ncat/) | Yes | Yes | Yes | Nmap project netcat implementation for manual TCP/UDP connections, listeners, TLS, proxying, and simple transfers. It is scriptable and more actively maintained than many netcat variants. |
| [OpenBSD nc](https://man.openbsd.org/nc) | Yes | Built in variant | Ports or WSL | Classic netcat-style tool for reading and writing network connections. Flags differ between OpenBSD, traditional, and Nmap variants, so scripts must name the implementation they expect. |
| [socat](https://repo.or.cz/socat.git) | Yes | Yes | Cygwin or WSL | General-purpose bidirectional relay connecting sockets, files, serial devices, TLS endpoints, Unix sockets, and processes. It is a precision tool for tunneling and test harnesses. |
| [openssl s_client](https://github.com/openssl/openssl) | Yes | Yes | Yes | Opens a TLS client connection and exposes certificates, negotiation, alerts, and protocol details. It is a TLS diagnostic client, not a full web client. |
| [Test-NetConnection](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection) | No | No | Built in | PowerShell connectivity test that combines ICMP, TCP-port checks, route information, and detailed diagnostics. It is the native Windows replacement for many ad hoc ping plus telnet checks. |
| [telnet client](https://learn.microsoft.com/windows-server/administration/windows-commands/telnet) | Optional package | Optional package | Optional feature | Creates an interactive plaintext TCP connection. It remains useful for manual protocol tests, but the protocol itself is insecure and the client is often not installed by default. |
| [ssh](https://www.openssh.com/) | Yes | Yes | Yes | Secure Shell client that also tests TCP reachability, authentication, key exchange, port forwarding, and bastion behavior. OpenSSH is the dominant implementation on Unix-like systems and is integrated into modern Windows. |
| [tcping variants](https://github.com/jtilander/tcping) | Yes | Yes | Yes | Small utilities that measure TCP connection-establishment time instead of ICMP echo time. Implementations vary, so verify the repository and flags before scripting around one. |

Operational notes:

- ss and lsof answer host-local ownership questions; they cannot explain a remote firewall decision.
- A successful TCP connect does not mean the application is healthy; test the protocol handshake too.
- For TLS services, check certificate name, chain, expiry, protocol version, and cipher separately.
- Prefer ncat or ssh port forwarding over ad hoc plaintext tunnels in untrusted networks.

## Packet capture and protocol analysis (12)

Capture tools provide ground truth when higher-level diagnostics disagree. Captures can contain credentials and personal data, so restrict capture scope, storage access, and retention.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [tcpdump](https://github.com/the-tcpdump-group/tcpdump) | Yes | Yes | Build with Npcap | Classic libpcap command-line capture tool using BPF filters. It is native on Unix-like systems; Windows compilation is possible with Npcap, but most Windows users choose Wireshark or pktmon. |
| [Wireshark](https://gitlab.com/wireshark/wireshark) | Yes | Yes | Yes | Graphical protocol analyzer with deep dissectors, display filters, streams, statistics, expert information, and export tools. It is the reference packet-analysis application. |
| [TShark](https://www.wireshark.org/docs/man-pages/tshark.html) | Yes | Yes | Yes | Command-line Wireshark analyzer that applies display filters, prints selected fields, converts captures, and supports scripted incident response. |
| [dumpcap](https://www.wireshark.org/docs/man-pages/dumpcap.html) | Yes | Yes | Yes | Efficient capture engine distributed with Wireshark, supporting ring buffers and privilege separation. Use it to capture and Wireshark or TShark to inspect. |
| [termshark](https://github.com/gcla/termshark) | Yes | Yes | Yes | Terminal UI for TShark with Wireshark-like navigation. It supports Linux, macOS, Windows, BSD, and Termux, but upstream releases have been slow since 2.4.0. |
| [Sniffnet](https://github.com/GyulyVGC/sniffnet) | Yes | Yes | Yes | Rust graphical traffic monitor showing live flows, endpoints, protocol distribution, geography, notifications, and reports. It is an overview tool rather than a byte-level dissector. |
| [Wiretap](https://github.com/aixisstudio/Wiretap) | Yes | Yes | Yes | Local-first application firewall and live network monitor that attributes outbound connections to processes and can block them with OS-native enforcement. Useful when the key question is which application is talking. |
| [mitmproxy](https://github.com/mitmproxy/mitmproxy) | Yes | Yes | Yes | Interactive interception proxy for HTTP, HTTPS, and WebSocket debugging. It requires explicit proxy configuration and trust of its local CA, so it is not passive network capture. |
| [ngrep](https://github.com/jpr5/ngrep) | Yes | Yes | Limited | Applies regular expressions to packet payloads while honoring capture filters. It is useful for plaintext protocols and much less useful where TLS encrypts application content. |
| [NetworkMiner](https://www.netresec.com/?page=NetworkMiner) | Mono or limited | Mono or limited | Yes | Passive forensic tool that extracts hosts, files, sessions, certificates, and credentials exposed by legacy protocols. The free edition is open source; professional features are commercial. |
| [pktmon](https://learn.microsoft.com/windows-server/networking/technologies/pktmon/pktmon) | No | No | Built in | Microsoft packet-capture and filtering diagnostic utility included with modern Windows. It requires administrative rights and avoids a third-party capture driver in many cases. |
| [editcap and mergecap](https://www.wireshark.org/docs/man-pages/) | Yes | Yes | Yes | Wireshark utilities for slicing, merging, deduplicating, converting, and inspecting capture files. They are essential when preparing evidence or reducing huge pcaps. |

Operational notes:

- Capture with a narrow BPF filter when possible, but verify that the filter does not remove retransmissions or ICMP errors you need.
- Record interface, direction, time zone, capture filter, drop count, and host identity in the case notes.
- Use dumpcap ring buffers for intermittent faults rather than keeping one unbounded capture file.
- Do not upload production captures to online analyzers without explicit approval and sanitization.

## DNS inspection and troubleshooting (13)

DNS tools expose which resolver answered, what records exist, how DNSSEC behaves, and whether encrypted transports work. A correct answer from the wrong resolver can still be the wrong answer for your client.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [dig](https://www.isc.org/bind/) | Yes | Yes | No modern native build | Flexible BIND DNS query tool with detailed control over record type, server, transport, DNSSEC, TCP, and tracing. ISC ended native Windows support in current BIND branches, so use WSL, doggo, or q on Windows. |
| [host](https://linux.die.net/man/1/host) | Yes | Yes | No | Simple DNS lookup utility for quick A, AAAA, MX, NS, and reverse queries. It is less verbose and less controllable than dig but often easier to read. |
| [nslookup](https://learn.microsoft.com/windows-server/administration/windows-commands/nslookup) | Yes | Yes | Built in | Interactive and noninteractive DNS lookup utility available across many systems. Output and behavior differ by platform, so it is best for basic checks rather than precise resolver analysis. |
| [doggo](https://github.com/mr-karan/doggo) | Yes | Yes | Yes | Modern Go DNS client with readable output, JSON support, reverse lookups, EDNS controls, and transports including UDP, TCP, DoH, DoT, DoQ, and DNSCrypt. |
| [kdig](https://www.knot-dns.cz/docs/latest/html/man_kdig.html) | Yes | Yes | WSL | Advanced DNS query utility from the Knot DNS project with strong support for DNSSEC, TLS, QUIC, multiple queries, and detailed response inspection. It targets Unix-like systems. |
| [drill](https://github.com/NLnetLabs/ldns) | Yes | Yes | WSL | Dig-like DNS tool from the ldns library with useful DNSSEC behavior and predictable output. It is common on Unix-like systems but not a native Windows tool. |
| [q](https://github.com/natesales/q) | Yes | Yes | Yes | Small Go DNS client supporting UDP, TCP, DoT, DoH, DoQ, ODoH, DNS stamps, dig-style flags, and structured output. It is a strong cross-platform modern alternative to dig. |
| [Resolve-DnsName](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname) | No | No | Built in | PowerShell DNS resolver cmdlet with structured objects, type selection, server selection, cache controls, and DNSSEC-related options. It is the native Windows scripting answer to dig. |
| [dnsx](https://github.com/projectdiscovery/dnsx) | Yes | Yes | Yes | Fast DNS resolution and enumeration toolkit for pipelines, supporting many record types, resolvers, retries, wildcard filtering, and JSON output. It is built for scale rather than interactive explanation. |
| [massdns](https://github.com/blechschmidt/massdns) | Yes | Yes | Limited | High-performance stub resolver for bulk DNS lookups using custom resolver lists. It is effective for large authorized reconnaissance jobs and easy to abuse if rate and scope are uncontrolled. |
| [whois](https://github.com/rfc1036/whois) | Yes | Yes | No native | Queries registration data for domains, IP addresses, and ASNs when a whois service exists. Output is inconsistent across registries and many registration details are now redacted or moved to RDAP. |
| [rdap](https://github.com/openrdap/rdap) | Yes | Yes | Yes | Client and library for Registration Data Access Protocol lookups, the structured successor to much of whois. It is useful when ownership, abuse contact, or registration dates matter. |
| [dnsperf](https://github.com/DNS-OARC/dnsperf) | Yes | Yes | No | Authoritative and recursive DNS performance measurement client that replays query files and reports rates, latency, loss, and response codes. It is for controlled benchmarking, not casual lookups. |

Operational notes:

- Test the system resolver, the configured recursive server, and the authoritative server separately.
- Compare UDP, TCP, DoH, DoT, and DoQ only when you understand which path the application actually uses.
- NXDOMAIN, NOERROR with no data, SERVFAIL, and REFUSED mean different things; do not collapse them into one failure state.
- DNSSEC validation failures can look like ordinary resolution failures unless you inspect the AD, CD, and DO bits and validation path.

## Monitoring platforms and alerting (12)

Monitoring platforms turn point-in-time diagnostics into history, alert thresholds, and operational context. Server platform support matters less than the range of agents, SNMP devices, exporters, and integrations the system can monitor.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [Zabbix](https://github.com/zabbix/zabbix) | Server yes | No server | Agent yes | Enterprise open-source monitoring platform for agents, SNMP, IPMI, synthetic checks, databases, cloud services, alerting, graphs, and distributed proxies. Current releases use AGPLv3; the server primarily targets Linux. |
| [LibreNMS](https://github.com/librenms/librenms) | Server yes | No | No server | Auto-discovering PHP and SNMP-centered network monitoring system with broad network-device support, alerting, inventory, polling, and API integrations. The supported server platform is Linux. |
| [Prometheus](https://github.com/prometheus/prometheus) | Yes | Yes | Yes | Time-series monitoring and alerting system using pull-based scraping, PromQL, service discovery, and exporters. It is not a complete dashboarding or long-term storage system by itself. |
| [node_exporter](https://github.com/prometheus/node_exporter) | Yes | Yes | Use windows_exporter | Prometheus exporter for Unix-like hardware and operating-system metrics. Collector coverage varies by OS; Windows users should use the separate windows_exporter. |
| [blackbox_exporter](https://github.com/prometheus/blackbox_exporter) | Yes | Yes | Yes | Prometheus prober for HTTP, HTTPS, DNS, TCP, ICMP, gRPC, Unix sockets, and WebSocket checks. It measures endpoints from the outside instead of relying on host agents. |
| [Nagios Core](https://github.com/NagiosEnterprises/nagioscore) | Server yes | Limited | Agent ecosystem | Long-running open-source monitoring engine based on host and service checks, plugins, notifications, and escalations. It is mature but requires more manual design than newer discovery-oriented systems. |
| [Icinga 2](https://github.com/Icinga/icinga2) | Yes | Limited | Yes | Monitoring engine originally derived from Nagios concepts, with distributed monitoring, a configuration DSL, APIs, and modern integrations. Agents and plugins cover heterogeneous environments. |
| [Checkmk Raw Edition](https://github.com/Checkmk/checkmk) | Server yes | No | Agent yes | Open-source monitoring edition with service discovery, agents, SNMP support, dashboards, alerting, and a large plugin library. The commercial editions add enterprise-scale and automation features. |
| [Netdata](https://github.com/netdata/netdata) | Yes | Yes | Limited | High-resolution metrics collector and visualization agent for systems, containers, applications, and network interfaces. It is strong for rapid troubleshooting but does not replace network-device monitoring. |
| [Smokeping](https://oss.oetiker.ch/smokeping/) | Yes | Limited | No | Long-term latency, jitter, and packet-loss measurement and graphing system. It is valuable for separating path-quality problems from server or application failures. |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Yes | Yes | Yes | Self-hosted status monitoring application for HTTP, TCP, ping, DNS, Docker, and other checks with notifications and status pages. It is simple and effective for small environments. |
| [ntopng](https://github.com/ntop/ntopng) | Yes | Limited | Yes | Web-based network traffic visibility system using nDPI application classification, flows, host views, alerts, and history. The community edition is open source and some advanced capabilities are commercial. |

Operational notes:

- Choose SNMP-centered tools for switches and routers, agent-centered tools for servers, and blackbox probes for user-visible service health.
- Alert on symptoms users experience, then use diagnostic measurements as context rather than paging on every probe artifact.
- Keep at least one independent probe path; monitoring hosted on the failing network may be unable to notify you.
- Record maintenance windows and topology changes or latency graphs will be misread as incidents.

## Traffic, flow, and interface visibility (12)

These tools answer how much traffic exists, which host or process creates it, and what long-lived flow metadata can be retained. They are usually passive and therefore safer than active scanning.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [iftop](https://pdw.ex-parrot.com/iftop/) | Yes | Yes | No | Terminal bandwidth display organized by communicating host pair. It answers which conversation is hot right now but does not provide durable history or process attribution. |
| [nethogs](https://github.com/raboof/nethogs) | Yes | Limited | No | Groups live bandwidth by process on Linux. macOS and FreeBSD builds can show connections but lack the same process mapping because full operation depends on the Linux /proc filesystem. |
| [vnStat](https://github.com/vergoh/vnstat) | Yes | Yes | No | Lightweight interface traffic accounting daemon using kernel counters. It preserves byte and packet history without capturing payloads. |
| [bmon](https://github.com/tgraf/bmon) | Yes | Limited | No | Linux bandwidth monitor with curses views, per-interface statistics, rates, and programmable output. It is operational telemetry rather than flow analysis. |
| [iptraf-ng](https://github.com/iptraf-ng/iptraf-ng) | Yes | No | No | Linux console network statistics tool showing interfaces, TCP/UDP conversations, LAN stations, protocol distribution, and packet sizes. It is useful on minimal servers but Linux-specific. |
| [nfdump](https://github.com/phaag/nfdump) | Yes | Yes | No | NetFlow v5, v9, and IPFIX collection, storage, filtering, aggregation, and analysis toolkit. It is a strong low-cost evidence layer. |
| [softflowd](https://github.com/irino/softflowd) | Yes | Yes | No | Passive flow exporter that observes packets with libpcap and emits NetFlow or IPFIX records. It turns a Linux or Unix sensor into a flow source. |
| [pmacct](https://github.com/pmacct/pmacct) | Yes | Limited | No | Network accounting and telemetry suite for flows, BGP, packet metadata, replication, and export to databases or streaming systems. It suits service-provider-style telemetry pipelines. |
| [darkstat](https://github.com/emikulic/darkstat) | Yes | Yes | No | Small packet-sniffing statistics daemon that serves interface graphs and host tables over HTTP. It is simple, lightweight, and far less rich than NetFlow or NSM tooling. |
| [speedometer](https://github.com/wardi/speedometer) | Yes | Yes | Limited | Python terminal bandwidth graph for interfaces, files, and custom data sources. It is a visualization convenience rather than a monitoring system. |
| [wireless-tools iw](https://wireless.wiki.kernel.org/en/users/documentation/iw) | Yes | No | No | Linux wireless configuration and inspection utility exposing interfaces, stations, channels, signal, bitrate, scan results, and regulatory information. |
| [wavemon](https://github.com/uoaerg/wavemon) | Yes | No | No | Linux terminal Wi-Fi monitor showing signal, noise, link quality, access-point details, and statistics. It helps distinguish wireless-layer problems from IP or application issues. |

Operational notes:

- Interface counters show volume, flow records show conversations, and packet capture shows content; choose the least invasive source that answers the question.
- NetFlow and IPFIX are samples or summaries depending on the exporter, not complete packet evidence.
- Per-process bandwidth requires host instrumentation and cannot be inferred reliably from a remote flow collector.
- Wi-Fi signal and retransmission data can explain latency that looks like an Internet fault.

## Throughput, latency, and performance testing (12)

Throughput tests actively generate traffic and can congest the path being measured. Use a controlled server, document direction and duration, and never run high-rate tests against shared production links without approval.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [iperf3](https://github.com/esnet/iperf) | Yes | Yes | Unofficial only | TCP, UDP, and SCTP bandwidth measurement tool officially developed for Linux, FreeBSD, and macOS. ESnet does not officially support Windows; use iperf2 or a different native tool there. |
| [iperf2](https://sourceforge.net/projects/iperf2/) | Yes | Yes | Yes | Actively developed network throughput, latency, jitter, loss, and responsiveness measurement tool with official native Windows support. iperf2 and iperf3 do not interoperate. |
| [netperf](https://github.com/HewlettPackard/netperf) | Yes | Yes | Limited | Benchmark for TCP, UDP, request-response, latency, and bulk throughput measurements. It is mature and scriptable, although packaging and platform support are less polished than iperf. |
| [nuttcp](https://linux.die.net/man/8/nuttcp) | Yes | Yes | Yes | TCP and UDP performance measurement tool supporting multicast, continuous tests, jitter, loss, and detailed reporting. It is common in research and troubleshooting but less widely packaged than iperf. |
| [Ethr](https://github.com/microsoft/ethr) | Yes | Yes | Yes | Cross-platform Microsoft network performance tool supporting TCP, UDP, HTTP, latency, connections-per-second, packets-per-second, bandwidth, and multi-protocol client-server tests. |
| [qperf](https://github.com/linux-rdma/qperf) | Yes | No | No | Linux-focused throughput and latency benchmark for TCP, UDP, SCTP, RDMA, and socket operations. It is especially useful in high-performance computing and RDMA environments. |
| [sockperf](https://github.com/Mellanox/sockperf) | Yes | No | No | Linux network latency and throughput benchmarking tool for TCP and UDP, with fine control over message sizes, pacing, and zero-copy behavior. It is designed for low-latency analysis. |
| [speedtest-go](https://github.com/showwin/speedtest-go) | Yes | Yes | Yes | Open-source command-line Internet speed-test client written in Go. Results depend on server selection and Internet path conditions, so it is not a controlled LAN measurement tool. |
| [librespeed](https://github.com/librespeed/speedtest) | Self-hosted web | Self-hosted web | Self-hosted web | Self-hosted HTML5 speed-test server measuring browser download, upload, ping, and jitter. It is useful for controlled internal tests but does not isolate Wi-Fi, browser, and server effects automatically. |
| [OpenSpeedTest](https://github.com/openspeedtest/Speed-Test) | Self-hosted web | Self-hosted web | Self-hosted web | Lightweight self-hosted browser speed test distributed as a simple web application or container. It is convenient for local network checks but measures only the browser-to-server path. |
| [wrk](https://github.com/wg/wrk) | Yes | Yes | No | Scriptable HTTP benchmarking tool that generates significant load using multiple threads and connections. It measures web-service performance, not raw network capacity. |
| [hey](https://github.com/rakyll/hey) | Yes | Yes | Yes | Small Go HTTP load generator that reports latency distribution, status codes, throughput, and errors. It is convenient for quick endpoint benchmarks but is not a full load-testing framework. |

Operational notes:

- Run the same tool and version at both ends; iperf2 and iperf3 are not compatible.
- Test TCP and UDP separately, in both directions, and with single and parallel streams.
- Compare throughput with latency under load; a fast link that buffers excessively can still perform badly for interactive traffic.
- Internet speed tests measure a shared path to a selected test server, not the capacity of your LAN or ISP in isolation.

## TLS, HTTP, and application-layer probes (10)

A network path can be healthy while the application fails. These tools validate certificates, protocol negotiation, HTTP behavior, redirects, headers, and timing from the client perspective.

| Tool | Linux | macOS | Windows | What it does |
|---|---|---|---|---|
| [curl](https://curl.se/) | Yes | Yes | Yes | Transfer tool and library supporting HTTP, TLS, DNS control, proxies, authentication, timing output, and many protocols. Its verbose and write-out modes make it a precise application-layer probe. |
| [HTTPie](https://github.com/httpie/cli) | Yes | Yes | Yes | Human-friendly HTTP client with readable headers, JSON handling, sessions, forms, files, and authentication helpers. It is designed for interactive API work rather than minimal dependency footprints. |
| [hurl](https://github.com/Orange-OpenSource/hurl) | Yes | Yes | Yes | Declarative HTTP testing tool that runs chains of requests and assertions from plain-text files. It is useful for repeatable smoke tests of routes, headers, bodies, and redirects. |
| [openssl s_time](https://github.com/openssl/openssl) | Yes | Yes | Yes | TLS timing utility in the OpenSSL suite that measures repeated connection behavior. It complements s_client when handshake cost rather than certificate detail is the question. |
| [testssl.sh](https://github.com/testssl/testssl.sh) | Yes | Yes | WSL | Comprehensive TLS configuration checker covering protocol versions, ciphers, certificates, vulnerabilities, HSTS, revocation hints, and common misconfigurations. It is a shell-driven auditor rather than a simple connectivity test. |
| [SSLyze](https://github.com/nabla-c0d3/sslyze) | Yes | Yes | Yes | Python TLS scanner that inspects certificate chains, protocol support, cipher suites, TLS extensions, session behavior, and selected misconfigurations with machine-readable output. |
| [sslscan](https://github.com/rbsec/sslscan) | Yes | Yes | Limited | Command-line TLS cipher and certificate scanner with concise output. It is quick for manual assessments, although testssl.sh and SSLyze generally provide deeper analysis. |
| [httping](https://github.com/folkertvanheusden/httping) | Yes | Yes | Limited | Measures HTTP or HTTPS response time using repeated requests, similar in spirit to ping but at the application layer. It helps separate web latency from ICMP reachability. |
| [websocat](https://github.com/vi/websocat) | Yes | Yes | Yes | Command-line WebSocket client, server, and relay. It is useful for testing real-time application paths that ordinary HTTP clients cannot fully exercise. |
| [grpcurl](https://github.com/fullstorydev/grpcurl) | Yes | Yes | Yes | Command-line client for interacting with gRPC services using reflection or protobuf definitions. It validates application behavior beyond TCP connectivity and TLS negotiation. |

Operational notes:

- Test DNS, TCP, TLS, HTTP status, redirects, and application body separately so the failing layer is unambiguous.
- A valid certificate does not prove the correct service or tenant answered.
- Save exact request IDs, timestamps, and response headers when reporting intermittent application faults.
- Load-test only targets and rates you are authorized to stress.

## Diagnostic decision guide

Start from symptoms, not from a favorite tool. This table keeps measurements honest by pairing each symptom with the layer that can actually explain it.

| Symptom | First measurement | If that passes | Do not conclude yet |
|---|---|---|---|
| Host does not respond | ping plus arp or ip neigh on the same LAN | Test TCP to the real service port | ICMP filtering can make a healthy host invisible |
| Service unreachable remotely | Test-NetConnection or ncat to the service port | Check local listener with ss, netstat, or lsof | A listening socket can still be behind a firewall or wrong interface |
| Intermittent slowness | mtr or Trippy for sustained per-hop loss | Compare application latency and server CPU or retransmits | Probe loss at one hop does not prove forwarded traffic is lost there |
| Website fails only for one network | curl verbose plus DNS comparison | Test TLS handshake and alternate resolver | A CDN can return different behavior by geography or address family |
| DNS looks wrong | q or dig to system resolver, recursive server, and authoritative server | Compare UDP, TCP, DoH, and IPv6 | One correct answer does not prove every client uses that resolver |
| Heavy traffic unknown | iftop or nethogs on the host | Use NetFlow, firewall logs, or interface counters | NAT and containers can hide the original process or device |
| Throughput lower than expected | controlled iperf2 or iperf3 both directions | Measure latency under load and packet loss | A single TCP stream often underfills a high-delay or lossy path |
| Wireless inconsistency | iw and wavemon signal, channel, bitrate, retransmits | Test wired Ethernet from the same client | Wi-Fi evidence cannot be inferred accurately from ping alone |
| TLS failure | openssl s_client plus testssl.sh or SSLyze | Verify certificate name, chain, time, and SNI | TLS can fail after TCP succeeds because of middleboxes or wrong hostnames |

## Reliable troubleshooting recipes

### Confirm whether the failure is DNS, TCP, TLS, or HTTP

1. Resolve the name with two independent tools or resolvers, for example `q example.com` and the system resolver path used by the application.
2. Connect to the service port with `ncat -vz host 443`, `Test-NetConnection host -Port 443`, or an equivalent native tool.
3. If TCP connects, inspect TLS with `openssl s_client -connect host:443 -servername host`.
4. If TLS succeeds, run `curl -v --write-out` with timing variables and compare total, connect, TLS, and first-byte times.
5. Only after those layers are separated should packet capture be necessary.

### Capture evidence without collecting everything

1. Identify one affected client, one server, one time window, and one failing transaction.
2. Apply the narrowest capture filter that still includes ICMP errors, retransmissions, resets, and both address families.
3. Start `dumpcap` or `tcpdump` with a ring buffer and record the exact command.
4. Reproduce the failure once, stop capture, and record packet drops reported by the capture tool.
5. Hash the original capture and edit only copies for sharing.

### Isolate a local neighborhood problem

1. Run `arp -a` or `ip neigh` immediately after a failed local connection.
2. Sweep the local segment with `arp-scan` on an authorized network.
3. Compare MAC vendor, interface, VLAN, and switch port evidence where available.
4. Test another device in the same access port or wireless cell.
5. Distinguish duplicate IP symptoms, wrong gateway, bad cable, port security, and wireless signal failure before blaming routing.

### Build a meaningful throughput baseline

1. Use two controlled endpoints on the intended path and record their CPU, NIC speed, offload settings, and clock synchronization.
2. Measure single-stream TCP, parallel-stream TCP, UDP at controlled rates, and reverse direction.
3. Measure latency while idle and latency under load, because bufferbloat changes user experience dramatically.
4. Repeat at different times and keep the exact commands with the results.
5. Treat Internet speed tests as external-path measurements, not controlled LAN baselines.

## Monitoring stack comparison

| Need | Good default | Why it fits | Main limitation |
|---|---|---|---|
| Network-device inventory and SNMP graphs | LibreNMS | Device discovery and broad vendor support | Linux-centered server and SNMP quality varies by device |
| General infrastructure monitoring | Zabbix | Agents, SNMP, templates, alerting, proxies, and mature operations | Requires design discipline and database care at scale |
| Metrics and cloud-native telemetry | Prometheus plus exporters | Powerful query language and service discovery | Not a complete dashboard, log, or long-term-storage platform alone |
| External service availability | blackbox_exporter or Uptime Kuma | Measures what a client can reach rather than what a host claims | Probe placement determines what the result means |
| Long-term latency evidence | Smokeping | Shows loss and jitter trends over time | Does not explain application root cause by itself |
| Traffic visibility by application | ntopng | Flows and nDPI classification in a usable interface | Some advanced features are commercial and packet visibility depends on placement |
| Fast host troubleshooting | Netdata | Per-second host metrics and immediate visual context | Not a substitute for centralized network monitoring |

## Platform quick reference

Platform support is not binary. The tables below show the practical command or application most administrators use first, then the main caveat that changes interpretation.

### Linux first-response kit

| Task | Command or tool | Caveat |
|---|---|---|
| Show listeners and process owners | `ss -tulpen` | Requires suitable privileges for complete process details |
| Map a connection to a process | `lsof -i -P -n` or Wiretap | Containers and network namespaces can make ownership non-obvious |
| Test a remote TCP port | `ncat -vz host port` | A refused connection and a timeout mean different filtering or routing outcomes |
| Capture packets briefly | `sudo tcpdump -ni any host example` | `any` changes link-layer format and can hide direction or interface detail |
| Inspect local neighbors | `ip neigh` | Shows cached state, not a guarantee of current reachability |
| Trace a path continuously | `mtr -n target` | ICMP rate limiting can imitate hop loss |
| Compare resolver behavior | `q name @resolver` or `dig name @resolver` | The system application may use NSS, systemd-resolved, or a different resolver path |
| Measure controlled throughput | `iperf3 -c server` | Use iperf3 at both ends and confirm CPU is not the bottleneck |

### macOS first-response kit

| Task | Command or tool | Caveat |
|---|---|---|
| Show listeners and sockets | `sudo lsof -i -P -n` | `ss` is not native macOS tooling |
| Capture packets | `sudo tcpdump -ni en0` or Wireshark | Interface names differ by hardware and VPN state |
| Inspect live process traffic | Wiretap or Sniffnet | Administrative rights and network-extension permissions may be required |
| Trace a path | `traceroute`, `mtr`, or Trippy | mtr usually needs sudo or permission setup |
| Query DNS | `dig`, `doggo`, or `q` | The graphical system resolver can use encrypted DNS or per-network settings outside `/etc/resolv.conf` |
| Measure throughput | `iperf3` | Wi-Fi power saving and interface selection can dominate results |

### Windows first-response kit

| Task | Command or tool | Caveat |
|---|---|---|
| Test a TCP port | `Test-NetConnection host -Port 443` | ICMP and TCP results are separate and should not be conflated |
| Query DNS structurally | `Resolve-DnsName example.com` | It uses the Windows resolver path rather than a manually selected library unless specified |
| Show connections | `netstat -ano` plus process ID lookup | Output is operational but less rich than Linux `ss` |
| Capture packets | `pktmon` or Wireshark | pktmon requires administrative rights; Wireshark usually uses Npcap |
| Trace a path | `tracert` or `pathping` | pathping is slower but produces useful loss statistics |
| Use Unix-style diagnostics | WSL plus mtr, dig, or tcpdump | WSL networking may not represent the exact host network path |
| Measure throughput | iperf2 or Ethr | iperf3 is not officially supported on Windows by ESnet |

## Security and authorization guardrails

- Do not scan, fuzz, replay traffic, intercept TLS, poison discovery protocols, or stress-test services without written authorization.
- Passive capture still creates sensitive evidence; restrict it as carefully as active testing.
- Use dedicated lab networks for hping3, tcpreplay, responder-style tooling, high-rate masscan, and throughput saturation tests.
- Rate limits are not a moral license. They only reduce operational risk after scope and permission are already established.
- Treat scan output as evidence with context, not as proof of exploitability or ownership.
- Prefer read-only measurements first when diagnosing production incidents.
- Record whether a command ran on the client, server, router, resolver, or a third-party vantage point.
- Protect exported pcaps, DNS logs, flow data, and speed-test server logs according to the most sensitive data they may contain.
- Keep administrative capture privileges off ordinary user accounts where possible.
- Validate third-party binaries and package repositories before installation, especially for niche ports of common tools.

## Measurement pitfalls

- **ICMP filtering:** ping failure is not service failure.
- **Reverse-path asymmetry:** traceroute shows one forward path, not necessarily the return path.
- **ECMP:** different probes can take different parallel paths, so one trace is not a complete map.
- **NAT:** source and destination identity changes across translation boundaries.
- **IPv6 fallback:** a host can appear healthy over IPv4 while its IPv6 service path is broken.
- **DNS caching:** local, resolver, authoritative, CDN, and negative caches all have different lifetimes.
- **TCP offloads:** capture on the sending host may show packets that differ from what the NIC transmitted.
- **Packet drops at the sensor:** a capture missing packets is not proof that the network dropped them.
- **Clock error:** one-way latency and forensic timelines are meaningless without synchronized clocks.
- **Sampled flow:** sampled NetFlow or sFlow can miss short connections and exaggerate rare events.

## Glossary

| Term | Meaning |
|---|---|
| BPF filter | Berkeley Packet Filter expression used by capture tools to select packets efficiently |
| Blackbox probe | Measurement made from outside the target, without relying on the target application to report health |
| ECMP | Equal-cost multipath routing, where flows can use different parallel paths |
| Flow | Metadata summary of packets sharing a conversation key over time |
| Happy Eyeballs | Client algorithm that races or orders IPv6 and IPv4 connection attempts so one broken family does not stall the application |
| Neighbor table | Local mapping between IP and link-layer addresses, such as ARP or IPv6 neighbor discovery entries |
| Path MTU | Largest packet size that can cross a path without fragmentation |
| Promiscuous capture | Capturing traffic not addressed to the local host when the interface and network permit it |
| SYN scan | Port scan that sends initial TCP SYN packets without completing normal application connections |
| Time to live | IPv4 hop-limit field used to prevent loops and exploited by traceroute to reveal routers |

## Contributing

Corrections are welcome, especially for platform support, deprecated tools, wrong URLs, unsafe defaults, and descriptions that do not match current upstream documentation. Please link to primary documentation when proposing a correction.

Maintained by [aixisstudio](https://github.com/aixisstudio), author of [Wiretap](https://github.com/aixisstudio/Wiretap), a local-first application firewall and network monitor.

## License

MIT
