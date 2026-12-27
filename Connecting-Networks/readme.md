<h1> Connecting Network Devices Using Different Cable Types </h1>

## About This Lab

For this lab, I used Cisco Packet Tracer to practice connecting different network devices using different types of network cables.

The goal was to understand which cable to use when connecting routers, switches, PCs, and servers. I also worked with different connection distances to understand when copper or fiber-optic cables are more appropriate.

This is part of my hands-on practice while studying networking fundamentals for CompTIA Network+.

## Devices Used

- 4 Routers
- 8 Switches
- 3 PCs
- 1 Server

## What I Worked On

I connected the devices based on the network topology provided in the exercise.

Some of the connections required copper straight-through cables, while others required crossover or fiber-optic cables.

Here are some of the connections I practiced:

| Connection | Cable Used |
|---|---|
| Router to Switch | Straight-through |
| Switch to Switch | Crossover |
| Switch to PC | Straight-through |
| Switch to Server | Straight-through |
| Router to Router (50 meters) | Crossover |
| Router to Router (250 meters) | Multimode fiber |
| Router to Router (3 kilometers) | Single-mode fiber |

## What I Learned

During this exercise, I learned that choosing the right cable is important when connecting network devices.

I practiced identifying the differences between:

- **Straight-through cables:** Traditionally used to connect different types of Ethernet devices, such as a PC to a switch.
- **Crossover cables:** Traditionally used to connect similar Ethernet devices, such as two switches.
- **Multimode fiber:** Used for fiber connections over shorter distances.
- **Single-mode fiber:** Used for longer-distance fiber connections.

**Network Topology:** Hybrid Topology, A combination of point-to-point and hierarchical/tree connections, with interconnected switches.

I also learned that Auto-MDIX can automatically adjust transmit and receive pairs on compatible Ethernet interfaces. However, this exercise assumes Auto-MDIX is disabled or unsupported, so selecting the correct cable is important.

## My Takeaway

This was a good exercise for understanding the physical side of networking. Before configuring IP addresses or troubleshooting connectivity, I need to understand how devices are physically connected.

I'm still building my networking fundamentals, and exercises like this help me become more comfortable with real-world networking concepts.

## Tools Used

- Cisco Packet Tracer
- Windows PC

**Learning Path:** CompTIA Network+ | Cisco CCNA | Networking Fundamentals
