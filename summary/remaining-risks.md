# Remaining Risks and Next Steps

The lab network is much safer than it was, but these risks remain or could not be tested.

## Remaining risks

| Risk | Why it matters | Suggested fix |
| --- | --- | --- |
| Weak passphrase if reused | A shared or guessable Wi-Fi passphrase can be cracked or leaked | Use a long, unique passphrase and never reuse it elsewhere |
| WPA2 instead of WPA3 | WPA3 is stronger, but this router does not support it | On a real router, use WPA3 where available |
| No guest network configured | Visitors and smart devices share one network with trusted devices | Use the router's Guest Network feature for visitors and smart devices |
| No MAC filtering | Any device with the passphrase can join | Optional: allow only known devices (MAC addresses can be copied, so this is not a replacement for a strong passphrase) |
| DHCP range not limited | More addresses are available than devices needed | Reduce the maximum number of users |

## Not tested in the simulation

- WPA3 and WPS
- Real firmware updates
- Real device updates and backups
- Smart-device default passwords
- Router logs and ongoing monitoring

## Real-world checklist to repeat on an actual home network

1. Change the router's default admin password.
2. Use WPA3, or WPA2 with AES, and a long unique Wi-Fi passphrase.
3. Turn off WPS, UPnP and remote management.
4. Update the router firmware and enable automatic updates on every device.
5. Create a guest network for visitors and smart devices.
6. Check the connected-device list for unknown devices.
7. Back up important files and test restoring them.

## Lessons learned

- An open Wi-Fi network lets anyone join and reach other devices.
- Small settings errors, such as a disabled wireless mode or a wrong subnet mask, can break a network completely.
- Always capture a "before" screenshot before changing anything, so the fix can be proved.
