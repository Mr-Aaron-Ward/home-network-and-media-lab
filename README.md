# Home Network and Media Lab

I built a two-device homelab to practice Linux administration, DNS troubleshooting, and self-hosting. A Raspberry Pi runs Pi-hole for DNS filtering, and a Lenovo ThinkCentre runs Jellyfin on Windows.

| Device | Configuration | Role |
| --- | --- | --- |
| Raspberry Pi 4 | 8 GB RAM, 128 GB microSD, Raspberry Pi OS (64-bit desktop) | Pi-hole and SSH |
| Lenovo ThinkCentre M710e SFF | Intel Core i5-7400, 16 GB RAM, 256 GB SSD, Windows 11 | Jellyfin media server |
| Windows test PC | Wired connection to the home router | SSH administration and DNS validation |

## Raspberry Pi setup

I wrote Raspberry Pi OS with Raspberry Pi Imager, configured the hostname and local account, and enabled SSH. I used the desktop for first boot and connected over SSH from Windows for administration.

![Raspberry Pi Imager confirming a successful write of Raspberry Pi OS with SSH enabled](docs/images/raspberry-pi-imager.webp)

## Network troubleshooting

After a modem restart, the Pi could get online but the Windows PC lost its wired connection. I moved both devices to LAN ports on the Wi-Fi router and left the router connected to the modem. Windows regained internet access, and I verified that the PC could reach the Pi by logging in over SSH.

## Pi-hole validation

I installed Pi-hole on the wired Pi and tested DNS from Windows with `nslookup` and the Pi-hole Query Log.

| Test | Observed result |
| --- | --- |
| Look up `example.com` | Pi-hole allowed the query. |
| Look up `doubleclick.net` | Pi-hole blocked both A and AAAA queries. |

![Pi-hole Query Log showing blocked A and AAAA lookups for doubleclick.net and allowed lookups for example.com](docs/images/pihole-blocking-test.png)

*Pi-hole blocked both address lookups for `doubleclick.net` and allowed both lookups for `example.com` from the Windows test PC.*

I configured the Windows Ethernet adapter to use Pi-hole and repeated the tests. The Query Log showed fresh allowed and blocked requests from the Windows client. The Pi currently uses a DHCP address. Reserving its IP in the router is the remaining step before relying on it for household-wide DNS.

Pi-hole filters at the domain level. YouTube in-video ads are outside the scope of this DNS filtering test because ads and videos can share domains.

## Jellyfin

I installed Jellyfin Server directly on Windows 11 on the Lenovo. The server uses a local Movies library for media files. A playback test from a separate device is still to be documented.

## References

- [Raspberry Pi setup guide](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [Pi-hole installation guide](https://docs.pi-hole.net/main/basic-install/)
- [Jellyfin Windows installation guide](https://jellyfin.org/docs/general/installation/windows/)
