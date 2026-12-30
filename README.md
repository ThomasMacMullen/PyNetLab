# PyNetLab

A hands-on network simulator for teaching and learning computer networking.

I built PyNetLab for the networking courses I teach. I wanted students to be able to build a network, make changes to it, and figure out why something works (or why it doesn't) without needing a room full of physical networking equipment.

With PyNetLab, you can design network topologies, configure devices, run commands and follow what happens to a packet as it moves through the network. Everything takes place inside the simulator. No real network traffic is generated.

PyNetLab is free and open source. It is written in Python using PySide6.

## Video introduction

[Watch Meet PyNetLab: A Free Network Simulator for Students and Educators on YouTube](https://youtu.be/ZqpN8RF7Zgg). The first video in the PyNetLab demonstration series introduces the simulator, its lab library, packet diagnostics and Dijkstra explorer.

## Download and get started

There are two ways to run PyNetLab.

| Download | Who it's for |
| --- | --- |
| **[Windows installer (RC6)](https://github.com/ThomasMacMullen/PyNetLab/releases/download/windows-installer-rc6/PyNetLab-1.0.0-Windows-x64-Installer-RC6-Controlled-Evaluation.exe)** | Windows users who want to try PyNetLab without installing Python. Public evaluation release, x64. |
| **[Version 1.0 source release](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/v1.0)** | Anyone who wants to run PyNetLab from Python, inspect the code or make changes. Stable source release. |

**New to PyNetLab?** Start with the [illustrated installation guide](docs/INSTALLATION_GUIDE.md), which walks through setup, a first-lab check, troubleshooting and uninstalling.

[All releases](https://github.com/ThomasMacMullen/PyNetLab/releases)

### Windows installation

The Windows RC6 installer is an unsigned public evaluation build, separate from the stable v1.0 source release. It has been manually tested on Windows 10 and Windows 11 (x64).

1. Open the [RC6 release page](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/windows-installer-rc6) and read the release notes.
2. Make sure the Microsoft Visual C++ x64 Redistributable (version 14.44.35207 or later) is installed. It is available from [Microsoft](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).
3. Download the installer and verify its SHA-256 checksum against the checksum published with the release.
4. Run the installer and follow the setup prompts.

No separate Python installation is needed. The installer is designed for per-user installation; the default location is under `%LOCALAPPDATA%\Programs\PyNetLab RC6 Controlled Evaluation`. Save your own projects somewhere separate from the application folder.

Because the installer is unsigned, Windows may display a security or publisher warning. Do not disable Windows security protections to install it. Use the source version instead if your institution does not permit unsigned installers.

To check the download in PowerShell, open a terminal in your download folder and run:

```powershell
Get-FileHash -Algorithm SHA256 .\PyNetLab-1.0.0-Windows-x64-Installer-RC6-Controlled-Evaluation.exe
```

Compare the result with the published checksum:

```text
a3f7ee2d4e2449c96a88052b7bdb12065185629776218c61fd6c4c1f8d4394e0
```

The [RC6 release page](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/windows-installer-rc6) contains the installer information and checksum. The version-specific [corresponding source package (R2)](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/windows-rc6-recipient-source-r2) is available separately at no charge. See [Licensing and source availability](#licensing-and-source-availability) below.

### Running from Python

Download and extract the [v1.0 source release](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/v1.0). Python 3.11 is the tested version. From a terminal in the extracted project folder, run:

```sh
python -m pip install -r requirements.txt
python run.py
```

You can also clone the repository if you would like to work with the latest development code:

```sh
git clone https://github.com/ThomasMacMullen/PyNetLab.git
cd PyNetLab
python -m pip install -r requirements.txt
python run.py
```

Use `python3` instead of `python` if that is how Python is installed on your system. The [packaging guide](docs/PACKAGING_GUIDE.md) contains additional information for developers.

## A look at PyNetLab

![Campus network in the PyNetLab topology editor, with Router 1 selected and its configuration controls visible](docs/screenshots/campus-topology.png)

This is lab 10, a campus network with two connected LANs. Select any device to inspect its configuration, or use the console to test connectivity between the networks.

The [screenshot gallery](docs/SCREENSHOTS.md) also shows the lab browser, simulated console, packet diagnostics and Dijkstra explorer. Screenshots were captured from the PyNetLab 1.0 source application on Linux; window appearance may differ on Windows.

## Your first lab

You don't need much networking experience to start exploring the simulator.

1. Launch PyNetLab and open the lab browser on the welcome screen.
2. Choose lab 02, **Switched LAN**.
3. Select PC 1 and enter `ping 192.168.1.11` in its console.
4. Examine the ARP and MAC tables and the event playback to see how the network delivered the ping.
5. Run the ping again. What changes now that the devices have learned the addresses?

Use `help` in a device console to see available commands. You can return to the lab browser from **File > Welcome and lab browser**. To fit the topology on screen, use **Teaching > Fit topology**.

Bundled labs open as unsaved working copies, so students can experiment without changing the original examples. Save your work as a separate project.

If you'd rather jump straight into troubleshooting, try [lab 07, Missing route](examples/07_missing_route.json). The ping is supposed to fail. Your job is to figure out why and fix it.

## What can you do with it?

| Networking topic | Topics and experiments |
| --- | --- |
| Ethernet and switching | MAC learning, ARP, ping, VLANs, 802.1Q trunks, common-tree Spanning Tree Protocol |
| IPv4 and IPv6 | Subnetting, connected and static routing, longest prefix matching, IPv6 Neighbor Discovery, ICMPv6 and dual-stack networks |
| Network services | DHCP pools, relay, reservations and exclusions; DNS A, CNAME and PTR records with TTL caching |
| Transport protocols | UDP listeners and packet loss; TCP connections, termination, reliable transfer, flow control and simplified Reno congestion control |
| Network security | Standard and extended ACLs, stateful firewalls, port security, NAT and PAT, DHCP snooping and Dynamic ARP Inspection |
| Dynamic routing | Single-area OSPF, weighted shortest paths, link failure and reconvergence |

Version 1.0 includes 76 example projects, seven topology views and 27 event filters. Its lab library runs from basic Ethernet experiments through more advanced routing, transport and security exercises.

A few features are especially useful for instruction:

- **Diagnostic timeline and packet inspector:** Filter recorded events, step through them, examine modeled packet fields in hexadecimal and binary, and export results to CSV.
- **Dijkstra explorer:** Follow the shortest-path algorithm one step at a time rather than just looking at the final routing table.
- **Subnet calculator:** Work through IPv4 and IPv6 address calculations and see the network and host portions of addresses.
- **Classroom activities:** Create activities with configuration checks that provide formative feedback on student work.

### Two experiments worth trying

For a look at dynamic routing, open [lab 67](examples/67_dijkstra_explorer.json) and choose **Teaching > Dijkstra algorithm explorer**. Select Router 1 and step through the relaxation table. Disable the link between Router 3 and Router 4, then recalculate. How did the shortest paths change?

For a TCP experiment, open [lab 38](examples/38_tcp_data_transfer.json). Select PC 1 and enter:

```text
tcp connect 192.168.1.2 8080
tcp send 1 "Hello, Server!"
show tcp window
```

Select Server 1 and run `show tcp received`. The **Teaching > Transport status** view shows the recorded connection state.

## Using PyNetLab in a classroom

PyNetLab is designed primarily for undergraduate networking and information technology courses. There is no need for students to work through all 76 labs in order. Pick the ones that match your course, or create your own topology from scratch.

One approach is to ask students to predict what will happen, run an experiment, and then explain the result using the event trace and console output. It is also a good way to give students a broken network to troubleshoot.

The student workbook includes 14 guided exercises. The lab catalog describes each of the 76 example projects, including the objectives, expected results and suggested evidence. Labs 72 through 74 demonstrate the classroom activity framework. Activity checks run on isolated copies of the configuration and are intended for practice, not secured grading.

### Teaching and learning resources

| Resource | Description |
| --- | --- |
| [Student guide](docs/STUDENT_GUIDE.md) | Getting around the simulator |
| [Student workbook](docs/STUDENT_WORKBOOK.md) | Guided hands-on exercises |
| [Lab catalog](docs/LAB_CATALOG.md) | The complete set of 76 labs |
| [Educator guide](docs/EDUCATOR_GUIDE.md) | Ideas for using PyNetLab in a course |
| [Instructor workbook](docs/INSTRUCTOR_WORKBOOK.md) | Instructor companion to the exercises |
| [Curriculum map](docs/CURRICULUM_MAP.md) | Matching labs and exercises to course topics |
| [Classroom deployment checklist](docs/CLASSROOM_DEPLOYMENT.md) | Planning a classroom deployment |
| [Classroom activity guide](docs/CLASSROOM_ACTIVITY_GUIDE.md) | Creating and running classroom activities |
| [Keyboard and accessibility guide](docs/ACCESSIBILITY.md) | Keyboard controls and accessibility features |

### Technical and protocol guides

- [IPv6](docs/IPV6_GUIDE.md)
- [Network services: DHCP and DNS](docs/NETWORK_SERVICES_GUIDE.md)
- [Transport protocols](docs/TRANSPORT_GUIDE.md)
- [Security and dynamic routing](docs/SECURITY_ROUTING_GUIDE.md)
- [Visualization and diagnostics](docs/DIAGNOSTICS_GUIDE.md)

## Working with projects

PyNetLab saves network configurations as JSON project files. Version 1.0 uses project format 11 and can open formats 1 through 10. Save upgraded projects as separate files if you need to retain compatibility with older versions.

The editor supports undo and redo for configuration and topology changes, with up to 100 in-memory configuration snapshots. Use Ctrl+Z to undo and Ctrl+Y or Ctrl+Shift+Z to redo. Undo and redo reset the simulator's runtime state without changing saved files.

Unsaved projects are periodically written to a local recovery snapshot (about 1.5 seconds after an edit). If the application closes unexpectedly, it can offer recovery on the next launch. You can also use **File > Recover unsaved project**. Recovery is not a replacement for saving your work: snapshots may lag recent edits and do not preserve live protocol state.

## What PyNetLab does not do

PyNetLab is a teaching simulator, not an emulator of a particular router or switch. All network behavior is modeled in memory. It does not send real packets or require access to a live network.

Events are deterministic and recorded as commands run. Protocol behavior is deliberately simplified where necessary to keep the underlying concepts visible. For example, OSPF events are computed rather than transmitted as actual protocol packets, and STP and OSPF are not modeled with real-time convergence timers. TCP Reno is a simplified single-loss model; there are no physical congestion queues, adaptive RTO, SACK, ECN or live TCP scheduling. Zero-window recovery requires an explicit read/resume. Security features are educational models rather than vendor implementations.

Saved projects contain configuration, not transient state such as live connections, learned addresses, counters or derived routes. Refer to the protocol guides for more details about each model.

The goal is to help students understand networking concepts. PyNetLab complements, rather than replaces, experience with physical equipment or production network software.

## Feedback and contributions

If you are an instructor using PyNetLab, I would love to hear how you are using it in your course. Suggestions for labs, improvements to existing exercises and reports of confusing or incorrect simulator behavior are welcome.

- Report bugs or suggest improvements through [GitHub Issues](https://github.com/ThomasMacMullen/PyNetLab/issues).
- For bug reports, include the PyNetLab version, operating system, the lab or project involved, and the steps needed to reproduce the problem.
- Pull requests are welcome. Please describe what changed and include tests where appropriate.

To run the test suite from the source directory:

```sh
python -m unittest discover -s test -v
```

Set the environment variable `QT_QPA_PLATFORM=offscreen` for headless GUI testing. GitHub Actions runs the test suite on pushes and pull requests.

## Version history and research

- [v1.0](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/v1.0) is the first major stable **source** release.
- [Windows Installer RC6](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/windows-installer-rc6) is the publicly available unsigned Windows evaluation installer.
- v0.9 remains available as an earlier stable source release.
- The v0.6 tag is the frozen CCSC Central Plains 2027 research baseline. Use that version when citing research conducted with that baseline, rather than attributing later features or results to it.

See the [release notes](RELEASE_NOTES.md), [changelog](CHANGELOG.md) and [citation information](CITATION.cff).

## Licensing and source availability

The original PyNetLab source code and documentation are licensed under the [MIT License](LICENSE). Third-party components, including Python and Qt for Python, are subject to their own licenses. See the [third-party notices](packaging/THIRD_PARTY_NOTICES.md).

For the Windows RC6 installer, the applicable installer notices and source-delivery information are included with the installed application, including `THIRD_PARTY_NOTICES.md`, `SOURCE_DELIVERY.txt` and the `dependency-notices/` directory.

The corresponding source for the exact RC6 installer is available from the version-specific source release:

- [RC6 recipient source R2 ZIP](https://github.com/ThomasMacMullen/PyNetLab/releases/download/windows-rc6-recipient-source-r2/PyNetLab-RC6-Recipient-Source-R2.zip)
- [Source release and checksum](https://github.com/ThomasMacMullen/PyNetLab/releases/tag/windows-rc6-recipient-source-r2)

Use that archive, not the automatically generated GitHub source ZIP or tarball, for the RC6 corresponding source package.

The Windows RC6 installer is a specific evaluation release. Other Windows, Linux and macOS evaluation packages produced by GitHub Actions are not public binary releases. Public distribution of later installer builds is separate from this release.

---

Developed by Thomas MacMullen, computer science lecturer and educator.
