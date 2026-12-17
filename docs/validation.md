# Validation results

## Test results
 
| Test | Expected | Observed evidence | Result |
|---|---|---|---|
| Hub-side peering | Both hub-to-spoke links connected | Both hub links reported Connected and Fully Synchronized | Confirmed for the hub-side views; full two-sided settings review remains open |
| Production route | `10.2.0.0/16` uses NVA `10.0.1.4` | NIC effective route was Active with that prefix and next hop | Confirmed; [cropped evidence](../evidence/prod-effective-route.png) |
| Development return route | `10.1.0.0/16` uses the same NVA | NIC effective route was Active with that prefix and next hop | Confirmed; [cropped evidence](../evidence/dev-effective-route.png) |
| Approved application flow | Production receives the development test response through the inspection path | Production received `DEV APPLICATION REACHABLE`; NVA counters recorded the TCP 8080 allow and established/related packets; a separate NVA capture showed `GET /` and `HTTP/1.0 200 OK` in both directions | Confirmed for the sampled exchange; [client result](../evidence/tcp-8080-client-response.png), [NVA counters](../evidence/nva-forwarding-counters.png), [packet capture](../evidence/nva-bidirectional-packet-capture.png) |
| Alternate port | Production to development TCP 8081 is denied | Client timed out after 5,002 ms; aggregate NVA drop counter increased during the surrounding test sequence | Timeout observed; exact drop and enforcing control unconfirmed |
| Reverse initiation | Development to production TCP 8080 is denied | Client timed out after 5,002 ms; aggregate NVA drop counter increased during the surrounding test sequence | Timeout observed; exact drop and enforcing control unconfirmed |
| NSG associations and rules | Intended subnet NSGs and explicit allow/deny rules are effective | Three subnet associations were checked. Three effective-rule exports showed 13 custom IPv4 rules matching the documented policy | Configuration reviewed; denial behavior was not isolated to a specific NSG rule |

