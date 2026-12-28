# PyNetLab screenshots

These are captures from the running PyNetLab 1.0 source application using Qt on Linux. They show actual bundled labs and simulator results, not mockups or screenshots of the Windows installer. The desktop theme may look different on another platform.

[Back to the project README](../README.md) | [Browse the lab catalog](LAB_CATALOG.md)

## Campus network

[Lab 10: Campus network](../examples/10_campus_network.json) shows two routers, two switches and four workstations. Router 1 is selected, so its configuration controls and IP address are visible.

![Campus network with two LANs joined by two routers; Router 1 is selected](screenshots/campus-topology.png)

## Lab browser

The welcome screen lists all 76 bundled labs. Students can search by number or topic and open a working copy without modifying the original example.

![Welcome screen showing 76 of 76 labs and the list of early networking exercises](screenshots/lab-browser.png)

## Simulation console

In [lab 02: Switched LAN](../examples/02_switched_lan.json), PC 1 runs `ping 192.168.1.11`. Four simulated replies are received, with no packet loss. This is a straightforward first exercise in connectivity and address learning.

![Switched LAN topology and the console showing four successful simulated ping replies and zero packet loss](screenshots/simulation-console.png)

## Packet playback and diagnostics

The same ping produces recorded events for the student to inspect. Here, an ARP request from PC 1 has been selected. The Ethernet broadcast destination MAC address is shown in decimal, hexadecimal and binary. PyNetLab displays modeled fields, not raw captured network packets.

![Diagnostic event timeline with an ARP request selected and its Ethernet broadcast destination MAC displayed in hex and binary](screenshots/packet-diagnostics.png)

## Dijkstra algorithm explorer

In [lab 67: Dijkstra explorer](../examples/67_dijkstra_explorer.json), Router 3 is being settled during iteration 3 of the shortest-path calculation from Router 1. The graph, tentative distances and edge relaxation table show how the algorithm reaches its final result.

![Dijkstra explorer at iteration three with five routers, colored route states and the edge relaxation table](screenshots/dijkstra-explorer.png)

---

[Download PyNetLab or run from source](../README.md#download-and-get-started).
