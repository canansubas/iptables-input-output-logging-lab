# iptables INPUT, OUTPUT and Logging Lab

## Description
This lab focuses on understanding how iptables firewall chains behave,
specifically INPUT vs OUTPUT traffic handling, DROP vs REJECT actions,
and the importance of logging for visibility.

All tests were conducted in a controlled home lab environment.

---

## Lab Environment

- Internet Connection: VDSL (lab-only)
- Router / Modem: TP-LINK VC220-G3u
- Host OS: Windows
- Virtualization: VirtualBox
- Guest OS: Kali Linux
- Network Interfaces:
  - eth0: Bridged (LAN)
  - eth1: NAT (Internet-facing)

---

## Lab Topology
```
[  Internet (VDSL) ]
        |
        v
[ISP Router / Modem]
[TP-LINK VC220-G3u ]
        |
        v
[  Host Machine    ]
[   192.168.1.x    ]
        |
        v
[  VirtualBox NAT  ]
[    10.0.2.1      ]
        |
        v
[  Kali Linux VM   ]
[    10.0.2.5      ]
```

---

## Tools Used

- iptables
- tcpdump
- ping
- journalctl / dmesg
- Web browser

---

## Baseline Behavior

Before applying firewall rules:

- Outbound internet access worked normally
- DNS resolution succeeded
- HTTPS traffic established TCP connections
- UDP 443 traffic observed (QUIC / HTTP/3)

---

## Experiment 1 – INPUT vs OUTPUT (ICMP Test)

### Firewall Rule

```
iptables -A INPUT -p icmp -j DROP
```
Observation

- ```ping 8.8.8.8``` failed
- DNS resolution still worked
- Outbound requests were sent, but replies were blocked

Conclusion

INPUT chain controls traffic entering the system.
Blocking INPUT can silently break connectivity even when OUTPUT is allowed.

---

## Experiment 2 – DROP vs REJECT (HTTPS)

### DROP Rule

```iptables -A OUTPUT -p tcp --dport 443 -j DROP```

Observation

- Websites attempted to load indefinitely
- Connection timed out
- No error returned to the client

### REJECT Rule

```iptables -A OUTPUT -p tcp --dport 443 -j REJECT```

Observation

- Connection failed immediately
- Browser displayed a connection error

Conclusion

DROP causes silent failures, while REJECT provides immediate feedback.
Both behaviors are useful in different security scenarios.

---

## Experiment 3 – Firewall Logging

### Logging Rule

```
iptables -I OUTPUT 1 -p tcp --dport 443 -j LOG --log-prefix "HTTPS_BLOCKED: "
iptables -I OUTPUT 2 -p tcp --dport 443 -j DROP
```

Log Observation

HTTPS_BLOCKED: OUT=eth1 SRC=10.0.2.5 DST=<external_ip> DPT=443

Conclusion

Firewall logging provides critical visibility into blocked traffic
and is essential for monitoring and incident response.

Key Takeaways

- INPUT and OUTPUT chains serve different purposes
- DROP and REJECT affect client behavior differently
- Logging is necessary to understand firewall decisions
- Silent blocking without logs reduces visibility

Security Perspective

Effective firewall configuration balances stealth and visibility.
Logging combined with selective drops allows defenders to monitor
activity without exposing defensive behavior.
