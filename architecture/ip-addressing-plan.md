# Addressing and resource names

Proposed single-region IPv4 plan. Check for collisions with sandbox ranges before approval to deploy.

| VNet | Address space | Subnet | Prefix | VM | Static NIC address |
|---|---|---|---|---|---|
| vnet-hub | 10.0.0.0/16 | snet-nva | 10.0.1.0/24 | vm-nva | 10.0.1.4 |
| vnet-hub | 10.0.0.0/16 | snet-mgmt | 10.0.2.0/24 | Reserved, empty | None |
| vnet-prod | 10.1.0.0/16 | snet-prod | 10.1.1.0/24 | vm-prod | 10.1.1.4 |
| vnet-dev | 10.2.0.0/16 | snet-dev | 10.2.1.0/24 | vm-dev | 10.2.1.4 |

Azure reserves .0 through .3 and .255 in each /24. Assign .4 statically on each Azure NIC and retain guest DHCP. Stable IPs keep next hops and host-specific rules predictable. The /16 blocks simplify summarization while the /24 subnets leave room for later tiers.

