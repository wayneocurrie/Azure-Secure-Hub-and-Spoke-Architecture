# Curated Evidence

These are cropped copies of selected screenshots captured during the lab. They are not the original screenshots. Original captures and raw evidence remain outside this repository.

The crops focus on relevant output and omit shell login prompts or unrelated route rows. They retain generic host labels and RFC1918 lab addresses so the network flow can be understood. They do not include subscription or tenant identifiers, Azure resource IDs, public IP values, credentials, or private keys.

| File | Source Observation | What It Supports |
| --- | --- | --- |
| `tcp-8080-client-response.png` | Figure 54 | Production client received the synthetic development HTTP response. |
| `nva-forwarding-counters.png` | Figure 55 | NVA forward chain showed the TCP 8080 allow and established/related counters after the test. |
| `nva-bidirectional-packet-capture.png` | Figure 56 | NVA capture showed the production request and development response on the same interface. |
| `prod-effective-route.png` | Figure 76 | Production NIC's active user route to the development prefix via the NVA. |
| `dev-effective-route.png` | Figure 77 | Development NIC's active user route to the production prefix via the same NVA. |
