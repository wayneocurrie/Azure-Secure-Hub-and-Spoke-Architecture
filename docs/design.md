# Architecture and technical design

## Security objective and trust boundaries

The lab models two isolated workload zones. Production may initiate one synthetic application flow to a development test listener; development is not allowed to initiate a new connection to production. Spoke-to-spoke traffic is routed through a single Linux network virtual appliance (NVA) in the hub. The design uses no direct spoke peering.

All workload addresses are private RFC1918 addresses. Azure Bastion provides the documented interactive management path; Bastion is not part of the application traffic path.

![Logical architecture](../architecture/logical.png)

![Topology and route intent](../architecture/topology.png)

The diagrams are design artifacts, not proof of deployed state. Verified observations and gaps are recorded in the [implementation](implementation.md) and [validation](validation.md) documents.

## Address plan

| Virtual network | Address space | Subnet | Subnet prefix | Workload |
|---|---|---|---|---|
| Hub | `10.0.0.0/16` | `snet-nva` | `10.0.1.0/24` | NVA, `10.0.1.4` |
| Hub | `10.0.0.0/16` | `snet-mgmt` | `10.0.2.0/24` | Reserved and empty |
| Production | `10.1.0.0/16` | `snet-prod` | `10.1.1.0/24` | Client, `10.1.1.4` |
| Development | `10.2.0.0/16` | `snet-dev` | `10.2.1.0/24` | Test service, `10.2.1.4` |
| Hub | `10.0.0.0/16` | `AzureBastionSubnet` | `10.0.3.0/26` | Azure Bastion |

The [addressing plan](../architecture/ip-addressing-plan.md) records the proposed ranges and naming. Verify address availability before reusing them in another environment.

## Peering and routing

The intended topology has two hub-to-spoke peerings and no direct spoke link. Peering provides VNet connectivity, not automatic spoke transit. Explicit UDRs on the workload subnets direct the opposite spoke prefix to the NVA:

| Route table | Destination | Next hop | Purpose |
|---|---|---|---|
| `rt-prod` | `10.2.0.0/16` | Virtual appliance `10.0.1.4` | Production request to development |
| `rt-dev` | `10.1.0.0/16` | Virtual appliance `10.0.1.4` | Return route and new-flow path |

The NVA subnet is not associated with either spoke route table, avoiding a routing loop. The NVA uses VNet peering routes to reach workloads and preserves their source addresses; no inter-spoke NAT is intended.

## NVA forwarding policy

The NVA is a single Ubuntu Linux VM with one network interface. Azure NIC IP forwarding and Linux IPv4 forwarding are separate requirements. Linux forwarding was enabled during the successful TCP 8080 tests.

The forward chain in the nftables table `inet capstone` applies these rules in order.

1. Drop invalid connection-tracking state.
2. Accept established and related packets so replies can return.
3. Allow a new TCP connection only from production `10.1.1.4` to development `10.2.1.4` on destination port 8080.
4. Drop other forwarded traffic.

![Traffic and enforcement design](../architecture/traffic.png)

This is network-layer filtering, not application-layer inspection. The test service used synthetic cleartext HTTP and carried no real data.

## NSG policy

Three subnet NSGs were created and associated with the production, development, and NVA subnets. The reviewed effective-rule exports contained these custom IPv4 rules:

| Priority | Direction and scope | Match | Action | Count |
|---|---|---|---|---:|
| 100 | Production outbound; NVA inbound and outbound; development inbound | TCP from `10.1.1.4/32` to `10.2.1.4/32`, destination port 8080 | Allow | 4 |
| 110 | Inbound on each workload/NVA subnet | TCP 22 from Bastion subnet `10.0.3.0/26` to the individual VM `/32` | Allow | 3 |
| 200 | Inbound and outbound on all three subnet NSGs | Any source, destination, protocol, and port | Deny | 6 |

The 13 custom rules matched the documented intended IPv4 policy in the downloaded exports. That confirms rule configuration, not that every traffic denial was caused by the NSGs. See [validation](validation.md) for the distinction.
