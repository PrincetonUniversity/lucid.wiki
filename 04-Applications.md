# Lucid applications

This document describes some of the more interesting Lucid applications.


### Pivot attack detection

Source: `examples/apps/pivotting_app`

Description: 
This program detects pivot attacks. **TODO: add a sentence describing what a pivot attack is, ideally with a link to a paper.** Packets, represented by the `eth_ip` event, arrive at the switch and trigger an `eth_ip` handler, which checks whether the packet is part of a pivot attack. The main criteria is the hash of the TCP payload, along with size of the packet and the timestamp. When it detects a suspicious packet, it generates a report event to `SERVER_PORT`.
