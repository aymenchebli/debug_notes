# Palo Alto Networks — Routing & Session Troubleshooting

## Routing Table (Multi-vsys / Virtual Routers)

List all virtual routers configured on the firewall (useful in multi-vsys environments to identify the target VR name):

```text
show routing resource
```

Display the full routing table for a specific Virtual Router (or all VRs if omitted):

```text
show routing route virtual-router <VR-NAME>
```

Display the FIB (Forwarding Information Base — active routes actually pushed to the data plane):

```text
show routing fib virtual-router <VR-NAME>
```

### Route Lookup (Longest Prefix Match)

Check which route and egress interface will be selected for a specific destination IP:

```text
test routing fib-lookup virtual-router <VR-NAME> ip 10.20.30.40
```

---

## Session Inspection & Filtering

### Inspect a Specific Session ID

Retrieve full session details: ingress/egress interfaces, security zones, matched Security Policy rule, NAT rule, application, and byte/packet counters:

```text
show session id 123456
```

*Key fields to check in the output:*
* `interface` (ingress -> egress) and `zone` (source -> destination)
* `rule` (matched Security Policy)
* `nat rule` (matched NAT Policy, if applicable)
* `session tracker stage` / `end-reason` (if the session is already closed or dropped)

### Filter Active Sessions

Filter sessions by destination IP and destination port:

```text
show session all filter destination 10.20.30.40 destination-port 443
```

Common multi-criteria filter example (source IP, destination IP, destination port, and protocol `6` for TCP / `17` for UDP):

```text
show session all filter source 192.168.10.5 destination 10.20.30.40 destination-port 443 protocol 6
```

Count matching sessions without dumping the full table:

```text
show session all filter destination 10.20.30.40 destination-port 443 count yes
```
