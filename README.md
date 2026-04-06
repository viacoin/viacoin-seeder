# Viacoin Seeder

`viacoin-seeder` is a crawler for the Viacoin network which exposes a list of reliable nodes via a built-in authoritative DNS server.

It continuously:

- crawls known peers over the Viacoin P2P protocol
- asks responsive peers for more peers
- filters nodes by service bits, version, reachability, and chain height
- answers DNS queries with currently known good nodes

## Important operational notes

- This software does not use RPC.
- This software does not require `viacoind`.
- You may run `viacoind` on the same VPS if you want, but the seeder works independently.
- For production, use `systemd`, not `screen` or `tmux`.
- The seeder writes persistent runtime files in its working directory, so choose that directory intentionally.

## Features

- regularly revisits known nodes to check availability
- bans nodes after enough failures or bad behavior
- keeps rolling uptime/reliability statistics
- very low CPU and memory requirements
- crawler threads run in parallel
- built-in DNS server
- support for overriding network seeds and network parameters from the CLI

## Repository name

Historically this repository may have existed under `bitcoin-seeder`. For Viacoin deployments, the relevant binary and defaults are Viacoin-specific.

## Requirements

Ubuntu/Debian:

```bash
sudo apt-get update
sudo apt-get install -y build-essential libboost-all-dev libssl-dev
```

## Build

```bash
make
```

This produces:

```bash
./dnsseed
```

## Ubuntu 24.04 / modern glibc note

On modern Ubuntu releases such as 24.04, glibc already provides `strlcpy`/`strlcat`. Older seeder code may carry local fallback implementations, which can cause a build failure due to duplicate definitions.

If you hit errors involving `strlcpy` or `strlcat`, add a compatibility guard so the local fallback implementation is skipped when the system libc already provides those functions.

## How a seeder actually works

The seeder is both:

1. a Viacoin P2P crawler
2. an authoritative DNS server

It does not serve a static A record. Instead, for names such as:

- `seed.viacoin.net`
- `x1.seed.viacoin.net`
- `x9.seed.viacoin.net`

it returns one or more currently known good Viacoin node IPs.

## DNS delegation model

The recommended setup is delegation, not a simple flat A record.

Example:

- `seed.viacoin.net NS seeder-1.viacoin.net`
- `seeder-1.viacoin.net A <public-ip-of-seeder-vps>`

In that model:

- `seed.viacoin.net` is delegated to the seeder host
- `seeder-1.viacoin.net` must resolve to the VPS running `dnsseed`

This means that operationally, updating the seeder often means updating the host record for the nameserver itself, not replacing `seed.viacoin.net` with a normal static A record.

## Basic usage

Example:

```bash
./dnsseed -h seed.viacoin.net -n seeder-1.viacoin.net -m hostmaster.viacoin.net
```

Arguments:

- `-h` = hostname being served
- `-n` = nameserver hostname returned in authority/SOA data
- `-m` = mailbox for SOA, with `@` replaced by `.`

## Useful CLI options

This Viacoin seeder supports:

- `-s <seed>` repeated multiple times to override bootstrap seed hosts
- `--p2port <port>` to override the P2P port
- `--magic <hex>` to override network magic
- `--minheight <n>` to override required chain height
- `-a <address>` to choose the bind address
- `-p <port>` to choose the DNS UDP port

Example with explicit bootstrap peers:

```bash
./dnsseed \
  -a 0.0.0.0 \
  -h seed.viacoin.net \
  -n seeder-1.viacoin.net \
  -m hostmaster.viacoin.net \
  -s 65.xxx.xxx.188 \
  -s 78.xxx.xxx.117 \
  -s 46.xxx.x.72
```

Replace these partially masked examples with known-good public Viacoin peers.

## Bootstrap guidance for thin networks

On a thin network, a fresh seeder may initially know too few nodes.

Symptoms:

- DNS answers contain only one IP
- `dnsseed.dump` contains very few good nodes

In that case, give the seeder a few known-good public peers using repeated `-s` options until it can discover more peers by itself.

Do not cut over production DNS until the seeder is returning a reasonable set of real Viacoin nodes.

## Testing locally

Run on a userspace port:

```bash
./dnsseed -a 0.0.0.0 -p 15353 -h seed.viacoin.net -n seeder-1.viacoin.net -m hostmaster.viacoin.net
```

Then query it directly:

```bash
dig @127.0.0.1 -p 15353 seed.viacoin.net
dig @127.0.0.1 -p 15353 x1.seed.viacoin.net
dig @127.0.0.1 -p 15353 x9.seed.viacoin.net
```

Inspect crawler state:

```bash
cat dnsseed.dump
cat dnsstats.log
```

## Runtime files

The seeder writes files in its working directory, including:

- `dnsseed.dat`
- `dnsseed.dump`
- `dnsstats.log`

For production, do not run it from an arbitrary checkout directory without thinking about persistence. Use a dedicated working directory such as:

```bash
/var/lib/viacoin-seeder
```

## Running in production

Do not use `screen` as your primary production method.

Use `systemd` so the service:

- starts automatically on boot
- restarts automatically after crashes
- has logs in `journalctl`

Typical production layout:

- source/build tree: `/srv/viacoin/viacoin-seeder`
- runtime state: `/var/lib/viacoin-seeder`
- systemd unit: `/etc/systemd/system/viacoin-dnsseed.service`

Example systemd service:

```ini
[Unit]
Description=Viacoin DNS Seeder
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/var/lib/viacoin-seeder
ExecStart=/srv/viacoin/viacoin-seeder/dnsseed -a 0.0.0.0 -h seed.viacoin.net -n seeder-1.viacoin.net -m hostmaster.viacoin.net
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now viacoin-dnsseed.service
```

## Port 53 note on modern Ubuntu

On modern Ubuntu systems, `systemd-resolved` may occupy the local DNS stub port and interfere with `dnsseed` binding to port 53.

If `dnsseed` appears to start but is not actually reachable on UDP/53, check for `systemd-resolved` listeners and disable the stub listener if this host is intended to be a dedicated DNS seeder.

## Running as non-root

Typically, binding directly to UDP/53 requires privileges.

Alternatives:

- run on a high port such as `15353` and redirect UDP/53 to it
- grant bind capability with `setcap`
- run as root under systemd on a dedicated VPS

Example:

```bash
setcap 'cap_net_bind_service=+ep' /path/to/dnsseed
```

## Verifying after deployment

Check service state:

```bash
systemctl status viacoin-dnsseed.service
ss -ulpn | grep ':53'
```

Check answers:

```bash
dig @<server-ip> seed.viacoin.net
dig @<server-ip> x1.seed.viacoin.net
dig @<server-ip> x9.seed.viacoin.net
```

Check pool size:

```bash
cat /var/lib/viacoin-seeder/dnsseed.dump
```

Do not cut over public DNS until the seeder is returning a healthy set of real Viacoin nodes.
