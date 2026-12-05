# Routing Troubleshooting

## 1. Objective
Validate routing troubleshooting on `PA-FW01` using `test routing fib-lookup`, `show routing fib`, `show arp all`, and `show counter global filter packet-filter yes delta yes`.

## 2. CLI Verification
### FIB Lookup Testing
```text
test routing fib-lookup virtual-router default ip 10.10.10.50
test routing fib-lookup virtual-router default ip 172.16.99.10
```

![FIB Lookup Troubleshooting](./01-fib-lookup-troubleshooting.png)

### ARP, FIB & Counters
```text
show arp all
show routing fib
show session all
show counter global filter packet-filter yes delta yes
```

![ARP and FIB Table Verification](./02-arp-and-fib-table.png)

## 3. Key Takeaways
* `test routing fib-lookup` verifies exact egress interface and next-hop forwarding.
* `show arp all` checks Layer 2 next-hop reachability.
* Global counters separate routing, multicast, and management drops.
