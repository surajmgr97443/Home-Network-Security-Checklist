# Evidence

Screenshots from the Packet Tracer lab. Passwords and the Wi-Fi passphrase must be hidden before any screenshot is committed.

## Before (insecure state)

| File | Shows |
| --- | --- |
| `before/00-router-setup.png` | Router Setup page after fixing the subnet mask |
| `before/01-topology-before.png` | Workspace with all three laptops connected |
| `before/03a-wireless-mode-disabled.png` | Network mode set to Disabled |
| `before/03-ssid-default.png` | SSID `Default` |
| `before/04-security-open.png` | Wireless security disabled |
| `before/04b-firewall-before.png` | Router firewall page |
| `before/05-admin-before.png` | Administration page with the default password |
| `before/06-device-before.png` | `ipconfig` on a trusted laptop |
| `before/07-ping-before.png` | Successful ping between laptops |
| `before/08-unauthorised-join.png` | Guest Laptop connected and pinging trusted laptops |

## After (secured state)

| File | Shows |
| --- | --- |
| `after/01-topology-after.png` | Workspace after securing the network |
| `after/02-admin-password-changed.png` | Administration page with the new password (hidden) |
| `after/03-ssid-renamed.png` | SSID `HomeNet-Secure` |
| `after/04-wpa2-enabled.png` | WPA2 Personal with AES (passphrase hidden) |
| `after/04b-firewall-after.png` | Firewall and filters enabled |
| `after/05-remote-management-off.png` | Remote management and UPnP disabled |
| `after/06-device-connected-after.png` | `ipconfig` on a trusted laptop with WPA2 |
| `after/07-ping-after.png` | Successful ping between trusted laptops |
| `after/08-unauthorised-blocked.png` | Guest Laptop blocked |

## Before you commit

- Hide the router password and the Wi-Fi passphrase in every screenshot.
- Check no real personal data appears.
- Keep file names exactly as listed so the checklist links match.
