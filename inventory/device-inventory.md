# Device Inventory

All devices were created in the Cisco Packet Tracer lab. Every device is mine and part of the simulation.

## Devices

| Device | Type | Connection | IP address (before) | IP address (after) | Role | Known? |
| --- | --- | --- | --- | --- | --- | --- |
| Wireless Router0 | WRT300N wireless router | n/a | 192.168.0.1 | 192.168.0.1 | Gateway, DHCP server | Yes |
| Laptop0 | Laptop with wireless module | Wi-Fi | 192.168.0.102 | (fill in from `ipconfig`) | Trusted | Yes |
| Laptop1 | Laptop with wireless module | Wi-Fi | 192.168.0.105 | (fill in from `ipconfig`) | Trusted | Yes |
| Guest Laptop | Laptop with wireless module | Wi-Fi | 192.168.0.100 | No address (blocked) | Untrusted test device | Yes (test only) |

## Network details

| Setting | Value |
| --- | --- |
| Network | 192.168.0.0/24 |
| Router IP | 192.168.0.1 |
| DHCP range | Starts at 192.168.0.100, up to 50 users |

## How the inventory was built

1. Listed every device placed in the lab.
2. Ran `ipconfig` in each laptop's Command Prompt to record its address.
3. Matched each address to its device using the link-local address and the device window title.
4. Confirmed there were no unknown devices apart from the deliberate Guest Laptop.

## Notes

- Laptops needed the wireless module (WPC300N or PT-LAPTOP-NM-1W) installed, with the laptop switched off first.
- The Guest Laptop represents an untrusted visitor or an attacker nearby. It was kept to prove that the open network allowed anyone in and that WPA2 blocked it.
- Device addresses can change after reconnecting, because they come from DHCP.
