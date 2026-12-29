# LocalPie 🥧

A PiHole in an Apple container that you can run locally. macOS 26+, Apple Silicon only (for now.)

## Requirements

You'll need macOS 26+ and [Apple `container`](https://github.com/apple/container). Free up ports `8081` and `5354` on localhost (they're defaults and you can change them in `.env`.)

## Running it

```bash
# Create and start (prints DNS IP)
./localpie up

# Show the current DNS IP
./localpie ip

# Shut it down
./localpie down

# Other stuff
./localpie status
./localpie logs
```

This does not survivce a reboot! Run `./localpie up`.

### Admin UI

Go to http://127.0.0.1:8081/admin

Password is in `.env`. To change the admin UI port, set `WEB_PORT` in `.env` (ports below 1024 need root), then run `./localpie up`.

### Configuration

All PiHole stuff will be in `pi-config`. You can change this in the little script if you'd like (make a backup!)

### DNS port

DNS is published on `127.0.0.1:5354` (`dig @127.0.0.1 -p 5354 example.com`). To change it, set `DNS_PORT` in `.env` (don't use `5353`, macOS mDNS uses it!) and then run `./localpie up`.

## Using it

macOS system DNS settings can't use a custom port, so you'll use the container IP. The example below is for my Wifi (See all services with `networksetup -listallnetworkservices` (i.e., not just Wifi.))

```bash
# Use it
networksetup -setdnsservers Wi-Fi "$(./localpie ip)"

# DO THIS BEFORE running ./localpie down
networksetup -setdnsservers Wi-Fi empty
```

`empty` reverts to DHCP-provided DNS. If you had manual DNS servers, note them first with `networksetup -getdnsservers Wi-Fi` and restore those instead.

ACHTUNG: A VPN (e.g. WireGuard) may override these DNS settings.

## Update PiHole

```bash
container image pull docker.io/pihole/pihole:latest
./localpie up
```

## License

[WTFPL](https://www.wtfpl.net/)
