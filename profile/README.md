# LineKeeper

Software for the people who keep production machines running: field
technicians, maintenance and plant engineers. Made by LineKeeper LLC.

| | What it is | Source |
|---|---|---|
| **LK Go** | Phone and tablet app: a dashboard and operator panel read straight from the PLC (Allen-Bradley Logix and SLC/MicroLogix, Siemens S7, Modbus TCP) | [lk-go](https://github.com/LnKeep/lk-go), Apache 2.0 |
| **LK Up** | A free maintenance system (CMMS) for plants | [lk-up](https://github.com/LnKeep/lk-up), Apache 2.0 |
| **LK On** | A touchscreen unit beside the machine that reads its controller and explains what the machine is doing | Closed source, [lnkeep.tech/on](https://lnkeep.tech/on) |
| **Docs** | User documentation for all three | [linekeeper-docs](https://github.com/LnKeep/linekeeper-docs) |

LK Go and LK On exchange a machine's HMI preset (dashboards and operator
panels) over the local network. LK Go and LK Up share no code.

Website: [lnkeep.tech](https://lnkeep.tech). Security issues: please use
private vulnerability reporting in the affected repository, not a public issue.
