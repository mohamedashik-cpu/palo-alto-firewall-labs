# Lab 03.1: Static Routes, Default Route & FIB Lookup Verification

## 1. Lab Objective
Inspect the `default` Virtual Router routing table, configure a static IPv4 route (`10.10.10.0/24`) via `ethernet1/2` (`192.168.10.254`), and verify RIB route installation (`A S`) and FIB forwarding lookup (`test routing fib-lookup`) on `PA-FW01`.

## 2. Static Route & Lookup Summary

| Parameter | Value |
| :--- | :--- |
| Virtual Router | `default` (id 1) |
| Destination Prefix | `10.10.10.0/24` |
| Next Hop | `192.168.10.254` |
| Egress Interface | `ethernet1/2` (`DMZ`) |
| Source IP | `192.168.10.1` |
| Route Flags & Metric | `A` (Active), `S` (Static), Metric `10` |

## 3. CLI Verification

Run the following commands in PAN-OS operational mode (`admin@PA-FW01>`):

```text
show routing route destination 10.10.10.0/24
test routing fib-lookup virtual-router default ip 10.10.10.50