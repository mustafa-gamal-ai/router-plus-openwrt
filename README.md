# Router+ OpenWrt packages

Custom feed for the Router+ router images. Everything here is ours: the
first-boot tunnel and the field defaults. The build tree
(`openwrt-capl6000-2305`) holds only the device port and the build script, and
pulls these in as a feed.

Consumed as an OpenWrt feed:

```
src-git routerplus https://github.com/mustafa-gamal-ai/router-plus-openwrt.git^v0.1.1
```

## Packages

### routerplus-tunnel

Brings the management tunnel up from the image's own defaults, so a router
that was factory reset or upgraded comes back without anyone touching it.

- `files/etc/uci-defaults/95-routerplus-tunnel` runs on a fresh overlay: first
  flash, the reset button, and also after a keep-settings sysupgrade, because
  `/etc/init.d/boot` runs every file in `/etc/uci-defaults` from `/rom` and the
  old overlay's deletions do not come back with the backup. It writes
  `network.rp_tunnel` (proto `sstp`) and a firewall zone for it, so the tunnel
  is reachable. It is idempotent.
- It deletes the three v2 rules (`Router-Plus-Firewall-22`, `-80`, `-443`,
  each `src '*'`) that published SSH and LuCI to the internet. Those rules were
  also what made the tunnel reachable, so the tunnel zone is created first and
  the rules are deleted second.
- `files/etc/init.d/routerplus-tunnel` and `files/usr/sbin/rp-tunnel-keepalive`
  re-dial with backoff. netifd never retries a failed proto handler, and a
  router nobody can log into would otherwise stay down.

Two switches at the top of `95-routerplus-tunnel`:

| switch | value | why |
| --- | --- | --- |
| `PASSWORD` | `01000` | fixed and identical on every router, by the client's decision. It is in the image, and `96-routerplus-defaults` writes it as root's password on first boot only, where shadow's root field is empty. |
| `NAME_MODE` | `mac` | the tunnel name is derived from the device MAC, so a reset comes back as the same router and the server can tell which one it is. v2 drew two digits, so only 90 names existed and two routers could knock each other off. |

**A unit still carrying the image default is not shippable until the per-unit rotation lands.** That is a gate, not a
value: the default exists so a router is not open to whoever reaches LuCI first, and the server's onboarding replaces it
with a credential unique to that unit. Until it does, the unit carries a password every other unit carries.

There is no switch for the LAN door and no closing either: LuCI and SSH stay reachable on the local network, because a
box whose tunnel has failed must still be reachable by whoever is standing in front of it. That was `TUNNEL_ONLY=1`,
a build-time variable for a mode the client rejected, and a variable is what somebody flips six months later without
knowing why it was rejected. What guards the door is the per-unit credential, described under "The LAN door" below.

The interface is written once and left alone, so a keep-settings upgrade keeps
the router's identity.

The tunnel is a management path only: `defaultroute 0`, `nodefaultroute` and
`peerdns 0` mean it never becomes the LAN's default route and never takes over
the site's `resolv.conf`. `--save-server-route` keeps the way back to the
server.

### routerplus-defaults

The settings the v2 provisioning script used to set, applied from the image's
defaults. Each one is written only where the value is still the stock default.

| what | value | stock value it replaces | where |
| --- | --- | --- | --- |
| LAN address | `192.168.182.1` | `192.168.1.1`, which collides with the ISP modem | `96-routerplus-defaults` |
| hostname | `Router-Plus` | `OpenWrt` | `96-routerplus-defaults` |
| timezone | `EET-2EEST,M4.5.5/0,M10.5.4/24`, Africa/Cairo | `UTC` | `96-routerplus-defaults` |
| banner | `Router+`, no version in it | the OpenWrt ASCII banner | `96-routerplus-defaults` |
| SSID | `Router Plus` | `OpenWrt` | `etc/init.d/routerplus-defaults` |
| country | `EG` on every radio | unset (world domain) | `etc/init.d/routerplus-defaults` |
| radios | enabled | as detected | `etc/init.d/routerplus-defaults` |
| encryption | `none` (portal authenticates) | none | `etc/init.d/routerplus-defaults` |
| disassoc_low_ack | `1` | unset | `etc/init.d/routerplus-defaults` |

The wireless part runs from an init script at `START=99` because
`/etc/config/wireless` does not exist when uci-defaults run: it is generated
from the detected radios. That script leaves the whole file alone unless every
interface still carries the generated SSID, so a site that renamed one keeps
everything.

`ENCRYPTION` is the single switch for a key instead of an open network; set it
to `psk2` and fill `KEY`. Nothing else in the file moves.

WPS is not configured anywhere because `wpad-basic-mbedtls` has no WPS option
compiled in; the option is absent from the binary, so there is nothing to turn
off.

## The LAN door, and why it is left open

SSH and LuCI stay reachable on the LAN. They used to be closed once a dial had
succeeded, with a window after each boot for a router that had never dialled -
tunnel-only with a grace period, and the grace period only covers the unit that
never dialled. A unit that dialled and then lost its tunnel is reachable only
through a tunnel that is down, so a customer's router can become a site visit
because of a firewall rule.

What guards the door is what is behind it: a unique per-unit root credential,
set before an image is considered shippable. Closing the LAN door is a
precondition recorded with that credential work, not a script here - a gate that
cannot be forgotten in a config.

What the dial still proves is recorded, because it is the only evidence that
this router has ever negotiated:

- `files/etc/ppp/ip-up.d/50-routerplus-tunnel` writes `/tmp/routerplus-tunnel.up`
  when pppd has negotiated an address. That is the only signal that says a dial
  succeeded: the sstp proto sends an interface-up update before it starts
  sstpc, so netifd's `up` is true during every attempt.
- `files/usr/sbin/rp-tunnel-keepalive` turns that into
  `/etc/routerplus/tunnel-proven`, naming the tunnel and the server it proved,
  so a router that was renamed or re-pointed is unproven again. It says a
  negotiation happened at some point, not that the tunnel is up now.

`/etc/routerplus` is listed in `/lib/upgrade/keep.d`, so the door stays closed
across a keep-settings sysupgrade. A factory reset wipes it, which is the point:
the router is unproven again because nothing is known about it any more.

LuCI is not part of this. 80 and 443 are closed from the LAN from the first
boot, so the web UI is tunnel only, and the door above is SSH.

## Open item: port 22 and the firewall zone

SSH listens on every interface and the firewall closes it: 22, 80 and 443 are
rejected from `lan`, the `wan` zone already rejects input, and the tunnel zone
accepts. This replaced an earlier build that pinned dropbear to `rp_tunnel`,
because a bind to an interface that is down leaves SSH unreachable from
anywhere, including the tunnel that comes back later.

What is not settled: whichever zone accepts input also exposes 22. The zone
uspot creates for the captive network, when Stage 2 lands, is the one to look
at. Check it on the first router that runs Stage 2:

    uci show firewall | grep -A8 "name='captive'"
    # then, from a client on the captive network:
    nc -v <router address> 22

If that zone accepts input broadly, either narrow its rules or bind SSH per
interface again: dropbear starts one instance per `config dropbear` section,
so a second section can bind a second interface without reopening the LAN.

## What a factory reset restores, and what it leaves alone

A reset wipes the overlay, so there is no site value left to preserve: the
image's defaults are all that remain. A keep-settings sysupgrade is the
opposite case, and there every value a technician changed survives because the
hook only touches stock values.

- restored by a reset: LAN address, hostname, timezone, banner, SSID, country,
  radio state, encryption, disassoc_low_ack, the tunnel and its firewall zone.
- left alone by an upgrade: anything no longer at its stock value, plus
  `/etc/config` as a whole, `/etc/dropbear`, `/etc/rc.local`, `/etc/crontabs`.

So a site where the technician renamed the SSID comes back from a reset as
`Router Plus`, not under its old name. A keep-settings upgrade keeps the
technician's name.

## Regulatory (country EG)

`country EG` is applied to every radio. From the `wireless-regdb` the image
ships (2025.07.10), Egypt allows:

```
(2402 - 2483.5 @ 40), (100 mW), NO-OUTDOOR
(5150 - 5250 @ 80), (200 mW), AUTO-BW, NO-OUTDOOR
(5250 - 5350 @ 80), (100 mW), DFS, AUTO-BW, NO-OUTDOOR
(5925 - 6425 @ 320), (250 mW), NO-OUTDOOR
```

Two things follow. Every band is indoor-only, so an outdoor mount is outside
the rules whatever the radio is set to. And Egypt does not list 5470-5725 or
5725-5875 at all, so a 5 GHz board left on a US or EU domain would transmit on
channels that are not permitted here. The CAPL-6000 has one 2.4 GHz radio
(AR9287), so on this board the country code fixes the 2.4 GHz set at 20 dBm
EIRP and channels 1 to 13.

ath9k also reads a regulatory hint from the board's EEPROM, and the effective
set is the intersection of that and the country option, so it is worth reading
`iw reg get` and `iw list` on a unit rather than assuming.

## Known limitation: two units on one site

Every unit ships the same SSID on every radio, and `wpad-basic-mbedtls` has no
802.11r, 802.11k or 802.11v, so there is no fast roaming. On a single-router
site that costs nothing. On a site with two units on one LAN a client can hold
a weak AP instead of moving to the near one.

Three options, in order of how much they change:

1. Accept it. One name, no package change. Right for every site with one unit.
2. A per-MAC suffix (`Router Plus-A1B2`), so the two names differ. Cheap, but
   it looks odd on a customer-facing SSID and clients still will not roam.
3. Swap `wpad-basic-mbedtls` for `wpad-mbedtls` and enable 802.11r. Real
   roaming, but it is a package change and a decision, not a default.

This is a decision for a site that actually has two units, not something to
settle in the image.

## Proof on a device

The route and DNS behaviour is set explicitly, but it is only proven on a
router running the image:

```
ip route show default          # one default, via the WAN gateway, no ppp device
ip route get 8.8.8.8           # resolves through the WAN gateway
cat /tmp/resolv.conf.d/resolv.conf.auto   # still the WAN's servers, tunnel up
iw reg get                     # country EG, and the channel set it allows
```

## Pinning

Tags are immutable here. The build tree points at a tag, never at a branch, so
a rebuild from what is written down produces the same packages. To change the
packages: commit, tag, and move the build tree's pin in its own commit.
