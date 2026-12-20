# Packet Tracer Lab Notes

## Topology

- 1 Wireless Router (WRT300N, firmware v0.93.3)
- 3 Laptops with wireless modules: `Laptop0`, `Laptop1` and `Guest Laptop`
- All laptops connect over Wi-Fi to the router at 192.168.0.1

## Build steps

1. Place the Wireless Router from Network Devices, then Wireless Devices.
2. Place three laptops from End Devices.
3. For each laptop: open the Physical tab, switch it off, install the wireless module (PT-LAPTOP-NM-1W or WPC300N), switch it on.
4. In each laptop's Config, Wireless0 page, set the SSID, authentication and DHCP.

## "Before" state (insecure)

| Setting | Value |
| --- | --- |
| Network mode | Disabled, then set to Mixed so devices could connect |
| Subnet mask | 255.255.255.252, then corrected to 255.255.255.0 |
| SSID | `Default` |
| Authentication | Disabled (open) |
| Admin password | Default |
| Firewall and filters | Not enabled |

Result: all three laptops, including the untrusted Guest Laptop, joined without a password and could ping each other.

## Changes made

| # | Change | Where |
| --- | --- | --- |
| 1 | Changed the admin password | Administration, Management |
| 2 | Enabled HTTPS web access | Administration, Management |
| 3 | Confirmed remote management and UPnP are disabled | Administration, Management |
| 4 | Renamed the SSID to `HomeNet-Secure` | Wireless, Basic Wireless Settings |
| 5 | Set WPA2 Personal with AES and a passphrase | Wireless, Wireless Security |
| 6 | Enabled the firewall and internet filters | Security |

## Reconnecting trusted devices

On `Laptop0` and `Laptop1`, in Config, Wireless0:

- SSID: `HomeNet-Secure`
- Authentication: WPA2-PSK
- Encryption: AES
- PSK pass phrase: the demo passphrase (not recorded here)
- IP configuration: DHCP

Then run `ipconfig /renew` and `ipconfig` in Command Prompt to confirm an address.

## Testing the guest

| Test | Settings on Guest Laptop | Expected result |
| --- | --- | --- |
| A | Old settings: SSID `Default`, no authentication | No address, ping fails |
| B | SSID `HomeNet-Secure`, WPA2-PSK, wrong passphrase | No address, ping fails |

## Files

- `home-network-lab-before.pkt`: the insecure starting state
- `home-network-lab-after.pkt`: the secured final state
