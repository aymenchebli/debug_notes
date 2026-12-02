# FortiGate — IPsec VPN Troubleshooting

## Quick Status Check

Check Phase 1 (IKE) and Phase 2 (IPsec SA) tunnel status:

```text
get vpn ike gateway <PHASE1-NAME>
get vpn ipsec tunnel summary
diagnose vpn tunnel list name <PHASE1-NAME>
```

---

## Live IKE Debug (Tunnel Not Coming Up)

Filter the IKE daemon debug to the remote peer public IP (RFC 5737 example `203.0.113.10`) to isolate Phase 1 / Phase 2 negotiation errors:

```text
diagnose debug reset
diagnose vpn ike log-filter clear
diagnose vpn ike log-filter dst-addr4 203.0.113.10
diagnose debug application ike -1
diagnose debug console timestamp enable
diagnose debug enable
```

Stop the debug session immediately after capturing the negotiation attempt:

```text
diagnose debug disable
diagnose debug reset
```

### Common IKE Log Errors to Watch For
* `no proposal chosen` / `negotiation failure`: Phase 1 or Phase 2 encryption/authentication/DH group mismatch.
* `peer SA proposal not match local policy`: Proxy ID (Phase 2 local/remote subnet selectors) mismatch.
* `probable pre-shared key mismatch`: PSK differs between local and remote gateways.
* `no response from peer` / `retransmit`: Remote peer unreachable, UDP 500/4500 blocked upstream, or wrong peer IP.

---

## Force Tunnel Renegotiation

Flush Phase 1 or Phase 2 SAs to force a clean renegotiation during live debug:

```text
diagnose vpn ike gateway flush name <PHASE1-NAME>
diagnose vpn tunnel flush <PHASE2-NAME>
```
