# Azure Secure Hub-and-Spoke Architecture

This project demonstrates the design and implementation of a secure hub-and-spoke network architecture in Microsoft Azure. The lab consists of three virtual machines representing a production workload, a development test service, and a Linux-based Network Virtual Appliance (NVA) deployed within a centralized hub network.

The architecture is designed to enforce network segmentation and controlled inter-environment communication, permitting test HTTP traffic from the production environment to the development environment over TCP port 8080 through the NVA.

All workloads utilize private IP addressing, with Azure Bastion providing secure administrative access without directly exposing the virtual machines to the public internet.

![Logical hub-and-spoke architecture](architecture/logical.png)

## Evidence highlights 

These are cropped copies of selected lab screenshots. The original screenshots are not included.

### Production client response

![Production client received the development test response](evidence/tcp-8080-client-response.png)

### NVA forwarding policy and counters

![NVA forwarding chain and counters after a permitted exchange](evidence/nva-forwarding-counters.png)

### Request and reply observed on the NVA

![Packet capture showing the TCP 8080 request and response](evidence/nva-bidirectional-packet-capture.png)

### Effective routes

![Production route to the development prefix via the NVA](evidence/prod-effective-route.png)

![Development return route to the production prefix via the NVA](evidence/dev-effective-route.png)

See the [evidence notes](evidence/README.md) for what each crop shows and how it was prepared.

## Explore the project

- [Architecture and technical design](docs/design.md)
- [Implementation record](docs/implementation.md)
- [Validation results](docs/validation.md)
- [Requirements](docs/requirements.md)
- [IP addressing plan](architecture/ip-addressing-plan.md)
- [Logical architecture diagram](architecture/logical.png)
- [Network topology diagram](architecture/topology.png)
- [Traffic and enforcement diagram](architecture/traffic.png)
