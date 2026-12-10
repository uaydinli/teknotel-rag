# OoklaServer performance and bandwidth reference

- **Scope:** Shared engineering reference for all Teknotel OoklaServer deployments.
- **Primary source:** Ookla Support, [Optimizing Server's Performance/Bandwidth](https://support.ookla.com/hc/en-us/articles/44460737262225-Optimizing-Server-s-Performance-Bandwidth) (13-page PDF supplied by the operator; document states it was updated six months before capture).
- **Source version:** OoklaServer 2.11.x concepts; recommendations are general and are not tied to a specific Linux distribution or server SKU.
- **Status:** Reference and assessment framework. This document does not authorize production tuning.

## 1. Executive interpretation

Ookla states that server performance depends on the combined behavior of hardware, network path, and TCP configuration. OoklaServer has no application-level configuration options that directly control its performance. Test connection count, connection type, and duration are selected by Ookla based on client type and ongoing data analysis.

Therefore:

1. Size the complete server and network path for expected **aggregate concurrent test demand**, not just the NIC link speed.
2. Measure the actual bottleneck before changing CPU, NIC, qdisc, congestion control, or socket buffers.
3. Treat TCP buffer sizing as a Bandwidth-Delay Product (BDP) exercise across the expected client mix.
4. Do not prioritize Speedtest traffic over ordinary web traffic with Speedtest-specific QoS queues.
5. Keep per-server public endpoints directly reachable; Ookla advises against proxying multiple OoklaServers behind one address with traditional load-balancing overhead.
6. Treat the values and commands below as verification and tuning guidance, not a universal sysctl profile.

## 2. Hardware sizing

### 2.1 CPU, cores, NUMA and single-thread performance

**Ookla guidance**
- OoklaServer is multithreaded and can use multiple CPU cores.
- Avoid multi-socket NUMA systems where practical.
- If NUMA is present, interconnect/memory transaction capacity must exceed the intended aggregate bandwidth and add minimal latency. Ookla's example for 40 Gbps aggregate traffic estimates approximately 56 Gbps internal transaction capacity after overhead.
- Single-thread performance still matters: an individual busy thread can become the bottleneck even when other cores are idle.
- Turbo behavior, cache hierarchy, instruction sets, interconnect speed, IO lanes, and NIC offload engines all affect packet processing. A simple MHz-to-throughput ratio is not reliable.

**Operational interpretation**
- Record vCPU allocation, CPU model/generation, NUMA topology, CPU frequency policy, and host/hypervisor contention.
- Do not infer capacity from vCPU count alone.
- For virtual machines, include hypervisor CPU ready/steal and virtual switch/uplink contention in the investigation.

**Read-only checks (Linux)**
```bash
lscpu
numactl --hardware 2>/dev/null || true
grep -m1 'model name' /proc/cpuinfo
```

### 2.2 Hyperthreading / SMT

Ookla generally recommends disabling Hyperthreading/SMT, or choosing CPUs without it, because it can impose a per-thread performance penalty and affect latency/jitter.

**Operational interpretation:** This is a vendor recommendation, not an automatic change request. Validate on the actual hardware and workload. In virtualized environments, the guest may not control physical SMT; review the hypervisor/host policy with the virtualization team. Compare repeatable latency and throughput results before and after any approved host-level change.

### 2.3 Memory

Ookla's guidance:
- For clients around 1 Gbps, memory generation is generally less important.
- DDR3 may be challenged by multiple 10 Gbps or faster workloads.
- DDR5, DDR4, or faster DDR3 is recommended for multiple 10 Gbps clients.
- Avoid low-power/low-speed DDR3 for service above 1 Gbps and avoid DDR2 or older.

**Operational interpretation:** Check memory capacity, speed, channel population, NUMA locality, and memory pressure. The document does not provide a universal RAM-per-test ratio.

### 2.4 PCIe and NIC

Ookla advises verifying:
- PCIe generation, lane width, and actual negotiated link—not just the slot's advertised maximum.
- The NIC's real interface type and chipset capabilities.
- Hardware offloads such as TCP TOE, LRO, and LSO, which vary by chipset/model.
- Enterprise/data-center NIC families are generally preferable to host-CPU-dependent chipsets.

Avoid USB NICs for OoklaServer traffic because latency can vary under load. A USB NIC may be suitable for a separate administrative interface.

**Read-only checks**
```bash
ip -br link
ethtool -i <interface>
ethtool <interface>
ethtool -k <interface>
lspci -nnk
```

For virtual NICs, guest output does not reveal all physical NIC/PCIe capabilities. Correlate with the hypervisor host and virtual-switch configuration.

### 2.5 DAC, fiber and 10GBASE-T

Ookla states that DAC generally has lower latency than fiber, and both are substantially faster in latency terms than 10GBASE-T; all are generally acceptable for 10 Gbps OoklaServer service. The additional 10GBASE-T latency should be considered when comparing paths.

### 2.6 Power and thermal behavior

Ookla recommends performance-oriented power settings over power-saving settings where IO scheduler/power controls affect bandwidth and latency. Adequate cooling is required; hot systems can behave differently from idle systems. Low-power CPUs should be avoided for OoklaServer workloads.

**Operational interpretation:** Check BIOS/firmware power profile, OS CPU governor, thermal throttling, fan/cooling health, and hypervisor power policy. Do not change production power profiles without a maintenance window and before/after measurements.

### 2.7 Load balancing

Ookla clients dynamically select available Speedtest servers. Ookla advises against proxying multiple OoklaServers behind a single address with traditional load-balancer overhead. Where multiple servers are deployed, expose each server as an independently selectable endpoint in line with Ookla's platform requirements.

## 3. Network design and path quality

### 3.1 Placement and connectivity

Place the server with as few network hops to Internet connectivity as practical. Public servers should offer low latency and high throughput. Every added network layer introduces another point requiring tuning and troubleshooting.

Measure and trend:
- RTT/latency and jitter;
- packet loss and TCP retransmissions;
- ingress/egress throughput and utilization;
- interface errors/drops;
- upstream congestion and routing asymmetry;
- hypervisor/vSwitch shaping and physical uplink contention.

Even small packet-loss rates can significantly reduce TCP throughput. Higher RTT increases BDP and the amount of data that must remain in flight.

### 3.2 QoS, DSCP and traffic prioritization

Ookla does **not** support or recommend prioritizing Speedtest traffic over other web traffic, and does not recommend Speedtest-specific queues. That can distort real-world user experience and test results.

Ookla does recommend sensible general traffic classes—for example, prioritizing voice over ordinary web traffic and downloads—where the network design already uses IP Precedence/ToS/CoS/DSCP. Do not create a special Speedtest priority class.

### 3.3 MTU, MSS and Path MTU Discovery

- Internet MTU is commonly 1500 bytes, but PPPoE, tunnels, VPNs, LTE/5G, and IPv6 paths can impose lower values.
- Oversized packets can fragment or be dropped when DF is set and the path MTU is smaller.
- TCP MSS is negotiated during the handshake. Speedtest adjusts to the negotiated MSS.
- MSS clamping may be appropriate where a known lower-MTU segment exists; do not apply arbitrary MSS values.
- PMTUD depends on the required ICMP feedback. IPv4 must permit ICMP type 3/code 4 (fragmentation needed); IPv6 uses ICMPv6 type 2 (Packet Too Big).
- PLPMTUD can probe MTU but may behave poorly on high-loss wireless paths, as described by Ookla.

**Read-only checks**
```bash
ip link show
tracepath -n <destination>
ping -M do -s 1472 -c 3 <destination>
```

The 1472-byte IPv4 ping payload is only a common 1500-byte Ethernet-path probe (20-byte IPv4 + 8-byte ICMP headers); adjust for the actual path and do not interpret a blocked ICMP echo as proof of an MTU fault. Use controlled tests and packet captures where necessary.

## 4. TCP tuning

Ookla notes that TCP tuning can improve high-throughput testing, but values must reflect BDP and the mix of clients and protocols. The document explicitly warns against over-allocation: excessive per-connection buffers can fill WAN device queues, increase drops, trigger congestion control, and degrade other flows.

### 4.1 Inspect current kernel settings

```bash
sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.core.default_qdisc
sysctl net.ipv4.tcp_rmem
sysctl net.ipv4.tcp_wmem
sysctl net.ipv4.tcp_mem
sysctl net.ipv4.tcp_moderate_rcvbuf
sysctl net.ipv4.tcp_window_scaling
sysctl net.ipv4.tcp_sack
sysctl net.ipv4.tcp_timestamps
getconf PAGESIZE
cat /proc/net/sockstat
```

### 4.2 TCP socket buffers and BDP

BDP estimates the amount of data required in flight to fill a path:

`BDP (bytes) = bandwidth (bits/s) × RTT (seconds) ÷ 8`

Ookla examples:
- 1 Gbps × 50 ms = 6.25 MB BDP.
- 100 Mbps × 150 ms = 1.875 MB BDP.
- For multiple parallel TCP connections, a first approximation of per-connection BDP is aggregate BDP divided by the number of active connections.

The number of connections differs by client and protocol. Ookla describes mobile clients using multiple connections, Chrome XHR with a six-connection example, and Firefox WebSockets scaling to 32 connections. These examples demonstrate why a single per-socket default cannot be optimized for one client only.

Linux controls:
- `net.ipv4.tcp_rmem`: per-socket receive minimum/default/maximum in bytes.
- `net.ipv4.tcp_wmem`: per-socket send minimum/default/maximum in bytes.
- `net.ipv4.tcp_mem`: global TCP memory thresholds in **pages**, not bytes. Convert using `getconf PAGESIZE`.
- `/proc/net/sockstat`: current socket and TCP memory use; compare observed use to global pressure/maximum thresholds over time.

Ookla's sample shows a 6.29 MB receive maximum and 4.19 MB send maximum, and explains that transmit capacity may need to be higher for download-heavy Speedtest traffic. These are illustrative sample values, not a prescribed profile for Teknotel.

**Sizing procedure**
1. Measure representative RTT and target bandwidth for the expected client population.
2. Calculate BDP for realistic high-percentile paths, not only the lowest-latency local client.
3. Estimate per-connection BDP using observed connection counts by client type.
4. Compare against current defaults/maxima and monitor `sockstat`, memory pressure, retransmits, and WAN queue drops.
5. Change one variable at a time under controlled load; retain a rollback and compare repeatable tests.
6. Check collateral impact on DNS and any other service sharing the host.

### 4.3 Congestion control: CUBIC and BBR

Ookla describes CUBIC as a common Linux default and generally adequate for wired environments. It is loss-based; in RF/mobile/Wi-Fi/satellite paths, packet loss may reflect radio conditions rather than congestion and can cause CUBIC to reduce its sending rate.

Ookla recommends evaluating BBR for high-loss/RF or other Long Fat Network (LFN) environments because it estimates RTT and available bottleneck bandwidth rather than relying solely on packet loss.

**Important:** This is not a blanket instruction to switch every Teknotel server to BBR. For stable wired data-center paths, CUBIC may be adequate. Test CUBIC and BBR against representative clients and paths, and check kernel support before any change.

Read-only checks:
```bash
sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_available_congestion_control
lsmod | grep -E 'tcp_(bbr|cubic)'
```

Ookla's BBR example pairs BBR with `fq` as the default qdisc. Do not assume that replacing an existing `fq_codel` or `mq` hierarchy with `fq` is safe without understanding the NIC queue topology and measuring the result. The vendor example is a test profile, not a universal command set.

### 4.4 Window Scaling

Ookla explains that the default 64 KB TCP window is too small for many modern high-BDP paths. Window Scaling is negotiated by both endpoints.

Relevant Linux controls:
- `net.ipv4.tcp_moderate_rcvbuf` — receive-buffer autotuning.
- `net.ipv4.tcp_window_scaling` — TCP Window Scaling.

Verify both are enabled where high-throughput TCP is required. Do not disable them as a performance workaround.

### 4.5 SACK

Selective Acknowledgement lets TCP retransmit missing segments more efficiently than retransmitting a larger acknowledged group. Ookla recommends ensuring SACK is enabled.

Verify:
```bash
sysctl net.ipv4.tcp_sack
```

### 4.6 TCP timestamps

Ookla notes that timestamps can assist retransmission timer behavior but may interact badly with some security appliances that interfere with packet sequencing. The document generally recommends disabling TCP timestamps, also noting timing-information/security considerations.

**Operational interpretation:** Do not disable timestamps blindly across production servers. First inspect current values and assess middleboxes, security appliances, client compatibility, and measured impact. Record the reason and rollback plan for any change.

Verify:
```bash
sysctl net.ipv4.tcp_timestamps
```

## 5. Baseline collection and performance evidence

Capture a baseline during a representative load window and an idle window. Use deltas/rates rather than relying only on lifetime counters.

### Host and CPU
```bash
date -Is
uname -a
lscpu
free -h
uptime
vmstat 1 10
```

### NIC and qdisc
```bash
ip -s link
ethtool -i <interface>
ethtool <interface>
ethtool -k <interface>
tc -s qdisc show dev <interface>
```

### TCP and sockets
```bash
ss -s
nstat -az
cat /proc/net/sockstat
sysctl net.ipv4.tcp_congestion_control
sysctl net.core.default_qdisc
sysctl net.ipv4.tcp_rmem
sysctl net.ipv4.tcp_wmem
sysctl net.ipv4.tcp_mem
```

### Ookla service and listeners
```bash
systemctl is-active ooklaserver
systemctl show ooklaserver -p ActiveState -p SubState -p MainPID
ss -lntup | grep -E ':(5060|8080)\\b'
```

### Test methodology

- Record server identity, OoklaServer version/build, OS/kernel, vCPU/RAM, NIC/driver, link rate, MTU, qdisc, congestion control, and relevant sysctls.
- Record client type (Web, Native, CLI, embedded), access network, approximate RTT, test time, and concurrent test count where available.
- Compare upload and download separately.
- Correlate throughput with CPU per-core utilization, CPU steal/ready, NIC byte/error/drop deltas, qdisc counters, TCP retransmission deltas, RTT, and upstream utilization.
- Repeat tests under comparable conditions. One speed test or a single snapshot is not a capacity benchmark.
- Do not run uncontrolled saturation tests on production links.

## 6. Teknotel deployment applicability

This is a shared reference; each OoklaServer must have its own verified inventory. Do not copy one host's tuning values to another host without measuring.

Known context from separate operator evidence:
- An Ankara OoklaServer deployment was previously reported on Ubuntu 22.04.5, kernel 5.15.0-208-generic, OoklaServer 2.11.5.2, with TCP/UDP 5060 and 8080 listeners. That is a dated operational snapshot, not a current health assertion.
- A separate three-VM inventory recorded Ubuntu 24.04.4, kernel 6.8.x, VMware, 8 vCPU, 15 GiB RAM, vmxnet3 10 Gbps, MTU 1500, and OoklaServer listeners 5060/8080. This inventory is dated 2026-10-23 and must not be conflated with the Ubuntu 22.04 Ankara host.
- Prior three-host TCP/NIC evidence showed CUBIC, `fq_codel` default qdisc, SACK enabled, timestamps enabled, and no evidence of an Ankara-specific guest NIC queue or congestion-control difference at that capture time. Snapshots are workload-dependent and do not prove path quality.

Before tuning any host, refresh its inventory and confirm that the values still apply.

### Per-host decision record

| Area | Required evidence | Change gate |
|---|---|---|
| CPU / NUMA / SMT | CPU model, vCPU, per-core load, steal/ready, NUMA topology | Reproducible CPU bottleneck and approved host-level plan |
| Memory | RAM speed/capacity, pressure, swap, TCP memory use | Measured memory pressure or inadequate buffer capacity |
| NIC / PCIe | Driver, chipset, link, negotiated PCIe width/speed, offloads | Confirmed NIC/PCIe bottleneck or error/drop issue |
| Network path | RTT, jitter, loss, route, utilization, ICMP PMTUD | Reproducible path impairment |
| MTU / MSS | Interface MTU, negotiated MSS, PMTUD behavior | Confirmed MTU black hole or fragmentation issue |
| TCP buffers | BDP, client connection count, rmem/wmem, sockstat | Measured buffer limitation without harmful over-allocation |
| Congestion control | CUBIC/BBR comparison on representative paths | Repeatable improvement for the actual client mix |
| qdisc | Full qdisc hierarchy and queue counters | Controlled evidence that queue discipline is limiting |
| Timestamps | Current value and middlebox/client compatibility | Specific documented issue or repeatable performance/security rationale |

## 7. Do not apply as blanket changes

The following are **not** universal deployment defaults:
- Disabling SMT/Hyperthreading on a shared virtualization host.
- Switching all servers from CUBIC to BBR.
- Replacing an existing qdisc hierarchy with `fq`.
- Increasing TCP send/receive buffers to the maximum without BDP and concurrency analysis.
- Disabling TCP timestamps without compatibility and impact assessment.
- Applying MSS clamping without a known lower-MTU path.
- Prioritizing Speedtest traffic with dedicated QoS queues.
- Hiding multiple OoklaServers behind a traditional proxy/load balancer.

## 8. Source coverage and limits

The Ookla document provides qualitative hardware/network recommendations and examples for TCP tuning. It does **not** provide:
- A numeric bandwidth-per-concurrent-test sizing formula.
- A fixed number of supported concurrent tests per CPU core or RAM amount.
- A universal server hardware SKU.
- A universal sysctl file suitable for every deployment.
- A guarantee that BBR, `fq`, or any individual tuning change will improve every path.

Capacity must be established with measured production demand, controlled benchmarks, and host/network telemetry.

## 9. Source

Ookla Support — [Optimizing Server's Performance/Bandwidth](https://support.ookla.com/hc/en-us/articles/44460737262225-Optimizing-Server-s-Performance-Bandwidth).

The recommendations in this reference are paraphrased from the supplied Ookla document. Teknotel-specific observations are explicitly identified as dated operator evidence; operational interpretations and change gates are engineering guidance, not claims made by Ookla.
