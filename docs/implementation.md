# Manual implementation record

## Implemented components

| Component | Recorded state | Notes |
|---|---|---|
| Hub VNet | `vnet-hub`, `10.0.0.0/16` | NVA subnet `10.0.1.0/24`; management subnet `10.0.2.0/24` reserved |
| Production VNet | `vnet-prod`, `10.1.0.0/16` | Workload subnet `10.1.1.0/24`; client `10.1.1.4` |
| Development VNet | `vnet-dev`, `10.2.0.0/16` | Workload subnet `10.2.1.0/24`; test listener `10.2.1.4` |
| NVA | Ubuntu Linux VM in `snet-nva` | Static private address `10.0.1.4`; one NIC |
| Bastion | Azure Bastion in the hub | Used for interactive shell access |
| NAT Gateway | `nat-hub` associated with the NVA subnet | A public IP was associated; outbound connectivity was not tested |
| Route tables | `rt-prod` and `rt-dev` | Each workload subnet was associated with its route table |
| NSGs | `nsg-prod`, `nsg-dev`, `nsg-nva` | Subnet associations and effective-rule exports were reviewed |
| Test service | Temporary Python HTTP listener | Synthetic response on TCP 8080, bound to the development VM |

The two spoke VMs were reported running without their own public IPs. The available record confirms the hub-side peering links were Connected and Fully Synchronized. A complete independent review of both spoke-side peering settings and absence of direct spoke links remains open.

## Build and verification sequence

1. **Created the network layout.** The hub and two workload VNets used separate, non-overlapping RFC1918 ranges. A management subnet was reserved but left empty.
2. **Connected the spokes through the hub.** Hub-side peerings were reported connected. Directional forwarding flags and the complete two-sided peering inventory still require a final review.
3. **Deployed the NVA and test VMs.** The NVA used a static private IP of `10.0.1.4`; the workload VMs used `10.1.1.4` and `10.2.1.4`. Bastion was used for shell access.
4. **Configured routing.** Each workload subnet received a route table directing the opposite spoke's `/16` prefix to the NVA. Both active NIC route views later showed that next hop.
5. **Configured forwarding.** Linux IPv4 forwarding and the nftables forward chain were present during the successful flow tests. The portal showed Azure NIC forwarding selected. A separate check of the saved NIC setting remains open.
6. **Applied NSGs.** Three subnet NSGs were associated and the effective-rule exports were reviewed. Those exports showed four application allows, three Bastion SSH allows, and six default-deny custom rules.
7. **Ran staged tests.** A synthetic TCP 8080 request and response crossed the NVA. Other-port and reverse-initiation attempts timed out; the evidence does not uniquely attribute those drops.
