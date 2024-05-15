# Lucid applications

The `examples` directory has many example lucid applications, some that target the compiler and others that target various Lucid backends. 

This document summarizes some of the interesting ones.

### Pivot attack detection

Source: `examples/apps/pivotting_app`
Target: Lucid interpreter
Description: 
 This program detects pivot attacks. 
 **TODO: add a sentence describing what a pivot attack is, ideally with a link to a paper.**

 Packets, represented by the `eth_ip` event, arrive at the switch and trigger an `eth_ip` handler, which checks whether the packet is part of a pivot attack. The main criteria is the hash of the TCP payload, along with size of the packet and the timestamp. When it detects a suspicious packet, it generates a report event to `SERVER_PORT`.

