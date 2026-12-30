---
description: https://github.com/AFK-in-RL/tsubasa
---

# Tsubasa - for your network

## Running WireGuard over Tsubasa on a lossy connection

Today, I want to introduce you to a project I think is pretty amazing.

You know,if u want quick Peer to Peer/or Server to Client Create network, Better choose its wg(wireguard)

How to create wg not hard, u can read i often 3 years write something.

Setting up WireGuard is pretty straightforward. I’ve written about it a few times over the past three years, so if you’re just getting started, feel free to check out those posts.

Today, though, I want to talk about something a little more interesting.

What if your WireGuard tunnel works just fine most of the time, but every now and then your connection starts dropping UDP packets?

That’s where [Tsubasa](https://github.com/AFK-in-RL/tsubasa) comes in. One of the things it can do is send a little extra data so the other end can recover some lost packets without waiting for a retransmission. That’s called forward error correction (FEC).

So how much of a difference does it actually make? Well, try it on your own network. I’d suggest getting a regular WireGuard tunnel working first. That way, you’ve got something to compare it with.

### Here’s my setup

I’m running Debian 13 on both machines. A is the server, and B is the client.

Before we get into it, a quick word about MTU. The usual Ethernet MTU is 1,500 bytes. Some networks use jumbo frames with an MTU of 9,000 bytes, but we’ll leave those for another day.

The connection on B has a lower MTU than you’d typically get on Ethernet. I’m using IPv6 between the two Tsubasa instances, and I’ve set the WireGuard interface MTU to 1,280 bytes, the minimum MTU for IPv6. You’ll also see `-mtu 1342` in my Tsubasa configuration. Those settings apply to different layers. The outer connection still needs room for the extra headers.

Here’s how a packet gets from B to A. Traffic flows the other way, too.

```
Client                                      Server

WireGuard connet to server         WireGuard ListenPort to client
      │                                       ▲
      ▼                                       │
127.0.0.1:15301                        127.0.0.1:<port>
      │                                       ▲
      │                                       │
      ▼                                       │
Tsubasa Client ◀══════════════════════▶ Tsubasa Server
                 IPv6 + FEC
```

### Download Tsubasa on both machines

Run the commands below as root. I’m using the Linux AMD64 build of v314.03. Check your architecture with `uname -m`. If you get something other than `x86_64`, pick the matching archive from the [releases page](https://github.com/AFK-in-RL/tsubasa/releases) and adjust the filename below.

```bash
mkdir -p /opt/tsubasa
cd /opt/tsubasa
archive=tsubasa-314.03-linux-amd64.tar.gz
curl -fLO "https://github.com/AFK-in-RL/tsubasa/releases/download/v314.03/$archive"
tar -xzf "$archive"
```

### Set up the server (A)

Install the server binary and take a look at the available options.

```bash
install -m 755 "$(find /opt/tsubasa -type f -name tsubasa-server -print -quit)" \
  /usr/local/bin/tsubasa-server
tsubasa-server -h
```

Generate a shared password and save it in a file that only root can read.

```bash
install -d -m 700 /etc/tsubasa

(
  umask 077
  printf 'TSUBASA_PASSWORD=%s\n' "$(openssl rand -hex 32)" \
    > /etc/tsubasa/server.env
)
```

You’ll need the same password on B in a minute. To see the line you’ll need to copy, run this on A.

```bash
cat /etc/tsubasa/server.env
```

Now create `/etc/systemd/system/tsubasa-server.service`.

```ini
[Unit]
Description=Tsubasa UDP Relay for WireGuard 
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
DynamicUser=yes
EnvironmentFile=/etc/tsubasa/server.env

ExecStart=/usr/local/bin/tsubasa-server \
    -listen [your eth? address ipv6/ipv4]:15300 \
    -upstream 127.0.0.1:<your wg tunnel ListenPort> \
    -transport udp \
    -mtu 1342 \
    -fec

Restart=on-failure
RestartSec=5
LimitNOFILE=65536
NoNewPrivileges=yes
ProtectHome=yes
ProtectSystem=strict

[Install]
WantedBy=multi-user.target
```

A few things to check before you start the service.

* For `-listen`, replace `2001:db8::1` with the IPv6 address you want Tsubasa to listen on. Make sure B can reach A on UDP port 15300. If you’re using IPv4, drop the brackets, as in `192.0.2.1:15300`.
* For `-upstream`, keep `127.0.0.1` and replace `57321` with the actual WireGuard `ListenPort` on A.
* I’m using `-mtu 1342` because of my particular setup. If you’re on a standard Ethernet connection, you can try leaving that line out on both machines and see how the defaults work for you.

Start the service and check its status.

```bash
systemctl daemon-reload
systemctl enable --now tsubasa-server
systemctl status tsubasa-server --no-pager
```

### Set up the client (B)

Now switch over to B and install the client binary.

```bash
install -m 755 "$(find /opt/tsubasa -type f -name tsubasa-client -print -quit)" \
  /usr/local/bin/tsubasa-client
tsubasa-client -h
```

Create the client’s environment file.

```bash
install -d -m 700 /etc/tsubasa
install -m 600 /dev/null /etc/tsubasa/client.env
vim /etc/tsubasa/client.env
```

Copy the entire `TSUBASA_PASSWORD=...` line from A’s `/etc/tsubasa/server.env` into this file and save it.

Next, create `/etc/systemd/system/tsubasa-client.service`.

```ini
[Unit]
Description=Tsubasa UDP Client for WireGuard
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
DynamicUser=yes
EnvironmentFile=/etc/tsubasa/client.env

ExecStart=/usr/local/bin/tsubasa-client \
    -listen 127.0.0.1:15301 \
    -server [connet server IP]:15300 \
    -transport udp \
    -mtu 1342 \
    -fec \
    -paths 1 \
    -v

Restart=on-failure
RestartSec=5
LimitNOFILE=65536
NoNewPrivileges=yes
ProtectHome=yes
ProtectSystem=strict

[Install]
WantedBy=multi-user.target
```

Set `-server` to the address and UDP port B uses to reach the Tsubasa server on A. Leave `-listen` set to `127.0.0.1:15301`. That’s where WireGuard will send its packets in the next step.

```bash
systemctl daemon-reload
systemctl enable --now tsubasa-client
systemctl status tsubasa-client --no-pager -l
```

### Point WireGuard at the local Tsubasa client

Here’s the part I like. You can usually leave the WireGuard configuration on A alone. On B, just comment out the old `Endpoint` under `[Peer]` and point it at the local Tsubasa client.

Here’s what my client configuration looks like, with the keys and addresses masked.

```ini
[Interface]
PrivateKey = **************************
Address = fe80:****::1/64,fd4a:****:****:****::1/64,10.***.***.1/24
Table = off
MTU = 1280

[Peer]
PublicKey = **************************
# Endpoint = [2001:db8::1]:*****
Endpoint = 127.0.0.1:15301
AllowedIPs = fe80:****::/64,fd4a:****:****:****::/64,ff02::/16,::/0,0.0.0.0/0
PersistentKeepalive = 30
```

Keep your own keys, addresses, and routing settings. I use `Table = off` because I handle routing myself. If you’re sending all your traffic through WireGuard, make sure B can still reach the Tsubasa server outside the tunnel.

One thing to watch out for is the WireGuard MTU. If you need to lower it, check both ends of the tunnel. You may need to adjust it on A as well as B.

Apply the changes on B using your usual WireGuard setup. Then send some traffic through the tunnel and run `wg show` to check the latest handshake and transfer counters.

### So, did it help?

Try the same workload over the original tunnel and then over Tsubasa. If you’re testing with ping, use the other end’s WireGuard address so you’re actually testing the tunnel. Compare packet loss and latency, and keep an eye on how much extra bandwidth FEC uses.

For me, this is one place where Tsubasa comes in handy. It’s just one way to use it, though. Have a look at the [project README](https://github.com/AFK-in-RL/tsubasa#readme) and see what else you can do with it.

And by the way, if you don’t see much of an improvement, there may only be so much you can do with the connection you’ve got. Sometimes you have to live with a few trade-offs. Other times, it’s worth trying a different approach.

Give it a shot, and good luck!
