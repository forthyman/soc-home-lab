# Network Architecture

## Design Philosophy

The network is designed with **security-first segmentation** from the ground up. Three isolated VLANs ensure that a compromise in one zone does not affect others — a principle directly borrowed from enterprise SOC architecture.

---

## VLAN Design

| VLAN | ID | Subnet | Purpose | VPN | Access |
|------|----|--------|---------|-----|--------|
| SOC | 88 | 192.168.88.0/24 | Security lab — Ubuntu, VMs | VPN | ↔ 20 |
| 20 | 20 | 192.168.20.0/24 | macOS — AI tools, study,  | VPN | ↔ SOC |
| 10 | 10 | 192.168.10.0/24 | Personal devices | VPN | Fully isolated |

---

## Traffic Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  MikroTik Chateau LTE6 ax                    │
│                                             │
│                                                              │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │
│  │  VLAN SOC    │   │   VLAN 20   │   │    VLAN 10  │    │
│  │ .88.0/24     │   │  .20.0/24    │   │  .10.0/24    │    │
│  │              │   │              │   │              │    │
│  │ Ubuntu Host  │   │ macOS Host   │   │  Personal    │    │
│  │  ├ Splunk    │   │  ├ AI Tools  │   │  Devices     │    │
│  │  ├ Win11 VM  │   │  ├ CompTIA   │   │              │    │
│  │  └ Kali VM   │   │  └  │   │              │    │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘    │
│         │    ↔ allowed ↔   │           blocked │            │
│         ▼                  ▼                   ▼            │
│        VPN               VPN                 VPN       │
└─────────────────────────────────────────────────────────────┘
         │                  │                   │
         ▼                  ▼                   ▼
      Internet           Internet            Internet
   (VPN IP exit)    (VPN IP exit)        (VPN IP exit)
```

---

## Security Design Decisions

### Why three VLANs?
- **Blast radius reduction** — if Kali VM is misconfigured and attacks escape, they hit only the SOC VLAN
- **Traffic isolation** — 20 research traffic (ChatGPT, GitHub) never mixes with attack simulation traffic
- **VPN separation** — SOC uses a personal VPN (full control, logging capability), 20/10 use VPN (privacy-focused)

### Why VPN for SOC, VPN for 20/10?
- SOC VLAN uses a self-hosted VPN — full visibility into tunnel traffic, no third-party logging
- 20 and 10 VLANs use VPN — zero-log provider, appropriate for personal/research traffic
- Different threat models require different solutions

### Why SOC ↔ 20 communication is allowed?
- Allows monitoring of AI VLAN from SOC (future use case)
- macOS on 20 VLAN can send files/screenshots to SOC via Telegram (operational workflow)
- HOME remains fully isolated — no exceptions

### Kill Switch implementation
- If the WireGuard tunnel drops, a firewall rule blocks all LAN traffic from exiting via `lte1`
- Prevents accidental de-anonymization or traffic leakage during tunnel reconnection

---

## Future Additions

- [ ] Add network diagram image (screenshot from Winbox)
- [ ] Document inter-VLAN firewall rule logic in detail
- [ ] Consider adding dedicated management VLAN
- [ ] Evaluate adding IDS/IPS (Zeek or Suricata) on SOC VLAN boundary
