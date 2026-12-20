# Home Network Security Checklist

A beginner cybersecurity project that reviews the security settings of a small home Wi-Fi network, fixes the weaknesses, and records a before and after checklist with screenshot evidence.

> **Important:** This project was done in a **Cisco Packet Tracer simulation** of a home network, not on a live network. Everything was tested only on devices I created myself in the lab.

## Project goals

- Build an inventory of the devices on the network
- Review the router's security settings
- Check updates and backups
- Fix the weaknesses and prove it with before and after evidence

## Lab environment

| Item | Detail |
| --- | --- |
| Tool | Cisco Packet Tracer |
| Router | Wireless-N Broadband Router (WRT300N), firmware v0.93.3 |
| Devices | 3 wireless laptops (2 trusted, 1 untrusted guest) |
| Network | 192.168.0.0/24, router at 192.168.0.1 |

## Repository structure

```
home-network-security-checklist/
├── README.md
├── inventory/
│   └── device-inventory.md
├── checklist/
│   └── before-after-checklist.md
├── packet-tracer/
│   ├── lab-notes.md
│   ├── home-network-lab-before.pkt
│   └── home-network-lab-after.pkt
├── evidence/
│   ├── README.md
│   ├── before/
│   └── after/
└── summary/
    └── remaining-risks.md
```

## Summary of results

| Area | Before | After |
| --- | --- | --- |
| Wi-Fi encryption | None (open network) | WPA2 Personal with AES |
| Wi-Fi name | Default name | Custom name that reveals nothing |
| Router admin password | Default | Changed to a long, unique password |
| Firewall and filters | Not enabled | Enabled |
| Remote management | Checked | Disabled |
| Unknown device access | Guest laptop joined freely and reached trusted laptops | Guest laptop blocked |

**Key finding:** on the open network, an untrusted laptop joined without a password and could ping both trusted laptops. After enabling WPA2 it could no longer connect.

## Two setup problems found along the way

1. The router's wireless network mode was **Disabled**, so no device could connect until it was set to Mixed.
2. The router's subnet mask was **255.255.255.252** (room for 2 devices only), so DHCP could not assign addresses. It was changed to **255.255.255.0**.

## How to read this repository

1. Start with `inventory/device-inventory.md` for the devices.
2. Read `checklist/before-after-checklist.md` for every check, the action taken and the evidence file.
3. Look in `evidence/` for the screenshots.
4. Read `summary/remaining-risks.md` for what was not covered.

## Privacy

- Passwords and the Wi-Fi passphrase are **not** written in this repository.
- Screenshots have passwords hidden. The passphrase used in the lab was a demo value, not a real home password.
- No real personal data, home address or real network details are included.

## Tools used

- Cisco Packet Tracer
- Windows Snipping Tool for screenshots
- Markdown for documentation

## Disclaimer

This is a learning project. The lab is a simulation and cannot test real-world features such as WPA3, WPS, real firmware updates or real backups. These are listed in `summary/remaining-risks.md`.

## Author

Suraj Pun Magar
