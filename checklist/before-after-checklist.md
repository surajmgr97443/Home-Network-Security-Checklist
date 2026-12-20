# Before and After Security Checklist

Status key: **Pass** = secure, **Fail** = weak, **Setup fix** = needed for the lab to work, **Not tested** = cannot be checked in the simulation.

## Summary

| Measure | Count |
| --- | --- |
| Security checks | 9 |
| Failed before | 7 |
| Passing after | 9 |
| Setup fixes | 2 |
| Not testable in simulation | 4 |

## Setup fixes (needed before testing)

| # | Check | Before | Action taken | After | Evidence |
| --- | --- | --- | --- | --- | --- |
| S1 | Wireless network mode | Disabled, so no device could connect | Set to Mixed | Wi-Fi working | `evidence/before/03a-wireless-mode-disabled.png` |
| S2 | Subnet mask and DHCP | 255.255.255.252, DHCP could not assign addresses | Set to 255.255.255.0 | Devices received addresses | `evidence/before/00-router-setup.png` |

## Security checks

| # | Check | Before | Action taken | After | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Wi-Fi encryption | Open, authentication disabled | Enabled WPA2 Personal with AES | WPA2 Personal, AES | Pass | `before/04-security-open.png`, `after/04-wpa2-enabled.png` |
| 2 | Wi-Fi name (SSID) | `Default` | Renamed to a custom name with no personal details | `HomeNet-Secure` | Pass | `before/03-ssid-default.png`, `after/03-ssid-renamed.png` |
| 3 | Router admin password | Default | Changed to a long, unique password | Changed | Pass | `before/05-admin-before.png`, `after/02-admin-password-changed.png` |
| 4 | Router firewall | Not enabled | Enabled | Enabled | Pass | `before/04b-firewall-before.png`, `after/04b-firewall-after.png` |
| 5 | Internet filters | Not enabled | Ticked all four filters | Enabled | Pass | `after/04b-firewall-after.png` |
| 6 | Web admin access | HTTP only | Enabled HTTPS | HTTPS enabled | Pass | `after/02-admin-password-changed.png` |
| 7 | Remote management | Checked | Confirmed disabled | Disabled | Pass | `after/05-remote-management-off.png` |
| 8 | UPnP | Checked | Confirmed disabled | Disabled | Pass | `after/05-remote-management-off.png` |
| 9 | Unknown device access | Guest laptop joined with no password and reached both trusted laptops | Enabled WPA2, tested guest with old and wrong settings | Guest could not connect | Pass | `before/08-unauthorised-join.png`, `after/08-unauthorised-blocked.png` |

## Trusted devices still work

| Check | Before | After | Evidence |
| --- | --- | --- | --- |
| Trusted laptops get an address | Yes | Yes, with WPA2 | `before/06-device-before.png`, `after/06-device-connected-after.png` |
| Trusted laptops can ping each other | Yes | Yes | `before/07-ping-before.png`, `after/07-ping-after.png` |

## Updates and backups

| Check | Result in this lab |
| --- | --- |
| Router firmware version | v0.93.3. Packet Tracer cannot download real updates, so the version was recorded only. |
| Device operating system updates | Not applicable in Packet Tracer. In a real home, turn on automatic updates on every device. |
| Backup of the configuration | The lab was saved as two files: `home-network-lab-before.pkt` and `home-network-lab-after.pkt`. These act as a backup of each state. |
| Restore test | Opening the "before" file restores the insecure state, which proves the saved lab can be restored. |

## Not testable in the simulation

| Feature | Why |
| --- | --- |
| WPA3 | Not available on this router |
| WPS | Not available in the simulation |
| Real firmware update check | The simulation cannot reach the internet |
| Real device backups | Simulated devices hold no real data |

## Optional extras not done

- Guest Network sub-tab on the router (exists but was not configured)
- Wireless MAC filter
- Limiting the DHCP range to the number of devices
