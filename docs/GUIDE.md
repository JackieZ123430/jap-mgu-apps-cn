# mgu-apps guide

The details behind the [README](../README.md): what iDrive Monitor checks, why and how wireproxy is set up, and what Node.js 22 installs. Paths below are from the repository root.

## iDrive Monitor

It shows the head unit's CPU, free memory, the apps' memory against their cap, swap and the graphics clock on
one page. It raises a short pop-up when the iDrive runs short:

- CPU at 90 % or more for 30 s
- under 500 MB free
- the apps at 1300 MB of their cap, or the cap refusing memory

At most one pop-up comes every 10 minutes, and none while reversing. It starts with the head unit, so the check
runs without opening the app. It reads three small system files every 10 s and nothing else.

Settings:

- **Pop-up when the iDrive is short of resources**: on by default.
- **Colour theme**.
- The page's *Test pop-up* button shows the pop-up once.

Known limits:

- The thresholds are fixed (see above). They were chosen on one car.
- The graphics clock is shown but never alerted on, because the GPU never idles on this unit.

## wireproxy

`jap-wireproxy` runs [wireproxy](https://github.com/whyvl/wireproxy) v1.1.3-mgu2, a client for the WireGuard®
protocol in userspace, to a WireGuard server you run yourself (a home router, a VPS), with a SOCKS5 proxy on
`127.0.0.1` for programs on the head unit. RideWatch and Moonride use it to reach your cameras and your PC from the
road.

Why use it rather than a hosted mesh VPN such as Tailscale:

- **Private.** The car talks to your server only. There is no account, no company coordination server that learns
  your devices, their addresses and when they connect, and no company relay. In one 5G session of the bench,
  Tailscale went through its relay in Amsterdam in 2 of 3 runs. That traffic is end-to-end encrypted, but it still
  passes through a server you don't run. With wireproxy, one peer, one key and one UDP port on your server
  are the whole setup.
- **Faster down.** Measured on the car against Tailscale 1.104.4: 140 against 94 Mbit/s on the home Wi-Fi, 47 to
  50 against 20 to 22 Mbit/s on 5G, and 1.6 to 3.2 times faster in the last 5G session.
- **Smoother video.** In that last session, after a first round on a weak link, a 60 s camera stream froze once
  per run through wireproxy (0.34 to 0.52 s, 30 frames per second) and 14 and 26 times through Tailscale (up to
  0.86 s, 21.5 and 27.8 frames per second).
- **Lighter.** 23 to 29 MB of memory, against 28 to 35 MB for Tailscale.

What it costs: Tailscale's upload was faster in most 5G runs (for example 6.7 against 3.7 Mbit/s); in a session
where the phone sharing its 5G was busy playing videos, wireproxy's longest freezes were longer; and wireproxy needs
a WireGuard server you can reach from the internet. Full numbers and conditions: the bench in the
[tool's README](../tools/jap-wireproxy/README.md#measured-on-the-car).

- Its WireGuard library caps the TCP send buffer of the userspace network stack. Without the cap, an upload on a
  slow 5G uplink froze video streams for 10 to 11 s; with it, the longest gap measured was 0.44 s.
- It picks the endpoint, MTU and that cap from the uplink: your home Wi-Fi (`HOME_SSID`, a LAN endpoint) or
  elsewhere (`ENDPOINT`, resolved by DNS over HTTPS).
- It does nothing until you write `/var/opt/jap-wireproxy/conf/wireproxy.conf` (and `settings`) as root, and says
  so in `systemctl status jap-wireproxy`. It refuses a proxy that is not on the loopback and a `[TCPServerTunnel]`.

Configuration, head-unit rules, tests and bench: [tools/jap-wireproxy/README.md](../tools/jap-wireproxy/README.md).

## Node.js 22

`jap-node22` is Node.js 22.23.4 from nodejs.org's unofficial-builds `linux-x64-glibc-217` flavour. The unit has
glibc 2.27, and the official build needs 2.28. It installs to `/var/opt/jap-node22/current/bin/node` and changes
nothing else: BMW's apps keep the system Node 8. Moonride's service (`jap-moonride`) and RideTube's service
(`jap-ridetube-d`) require it and call it by that path. See [tools/jap-node22/README.md](../tools/jap-node22/README.md).
