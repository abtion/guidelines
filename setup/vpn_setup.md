# VPN setup

Abtion has a WireGuard VPN that makes your traffic look like it comes from the Copenhagen office, even when you work from somewhere else.

You need it when a customer's system only accepts connections from our office addresses. A typical example is a database with an IP allowlist.

## Get access

Ask in the Slack channel #access-and-permissions for VPN credentials for the CPH office.

You will get your WireGuard config file as a link from [secret.abtion.com](https://secret.abtion.com). The link can only be opened once, and it expires after 24 hours if nobody opens it. Open it soon, and save the content in your private 1Password vault straight away. If the link has expired or was already opened, ask for a new one in #access-and-permissions.

The config file looks like this, with real values instead of the placeholders:

```ini
[Interface]
PrivateKey = <your private key>
Address = <your VPN address>

[Peer]
PublicKey = <server public key>
Endpoint = <endpoint>
AllowedIPs = <addresses to send through the VPN>
```

The config file is a secret: it contains your private key. Save it in your private 1Password vault, and never put it in a repo, a chat message or a ticket. See [Sharing sensitive information](https://inside.abtion.com/tools_and_services/sharing_sensitive_information.html).

When you no longer need the VPN, ask in #access-and-permissions to have your access removed, as described in [Access and permissions](https://inside.abtion.com/tools_and_services/access_and_permissions.html).

## Ubuntu / Linux

Tested on Ubuntu 24.04.

### Install WireGuard

```sh
sudo apt install wireguard
```

### Add the config

Create the config file and paste in the content you got:

```sh
sudo nano /etc/wireguard/abtion.conf
```

Make it readable by root only:

```sh
sudo chmod 600 /etc/wireguard/abtion.conf
```

The file name decides the tunnel name, so `abtion.conf` gives you a tunnel called `abtion`.

### Note your own address

Before you start the VPN, note the address you have without it. If the tunnel is already running, stop it first (`sudo wg-quick down abtion`, or `sudo systemctl stop wg-quick@abtion` if it starts at boot).

```sh
curl -s https://api.ipify.org
```

### Start the VPN

```sh
sudo wg-quick up abtion
```

### Check that it works

Run the same command again with the VPN up:

```sh
curl -s https://api.ipify.org
```

If all your traffic goes through the VPN, it now shows a different address: the office address. See [AllowedIPs](#allowedips) if it still shows your own address.

Then connect to the customer system you need, and run:

```sh
sudo wg show
```

Look for a `latest handshake` from the last few minutes. WireGuard only makes a handshake when traffic goes through the tunnel, so an idle tunnel can show no recent handshake. If there is still no handshake right after you tried to reach the customer system, the tunnel is not talking to the server.

### Stop the VPN

```sh
sudo wg-quick down abtion
```

### Start the VPN at boot (optional)

Stop the tunnel if it is running, then let systemd start it now and at every boot:

```sh
sudo wg-quick down abtion
sudo systemctl enable --now wg-quick@abtion
```

From then on, use `sudo systemctl stop wg-quick@abtion` and `sudo systemctl start wg-quick@abtion` instead of `wg-quick down` and `wg-quick up`. Run `sudo systemctl disable --now wg-quick@abtion` to turn it off again.

## macOS and Windows

> **Not yet tested by us.** If you set it up on macOS or Windows, please update this section.

1. Install the official [WireGuard app](https://www.wireguard.com/install/).
2. Save the config file you got as a file on your computer, for example `abtion.conf`. Do not save it in a folder that syncs to the cloud.
3. In the WireGuard app, choose **Import tunnel(s) from file** and select the file.
4. Activate the tunnel.
5. Delete the local file permanently (empty the Trash or Recycle Bin too), so the only copies are in 1Password and in the WireGuard app.

## AllowedIPs

`AllowedIPs` in the `[Peer]` section decides which traffic goes through the VPN:

- `0.0.0.0/0` sends all your IPv4 traffic through the office. It does not cover IPv6.
- A list of specific addresses, for example `x.x.x.x/32, y.y.y.y/32`, sends only the traffic to those addresses through the office. Everything else uses your own connection.

If you only list the customer addresses you need, `curl -s https://api.ipify.org` shows your own address. That is expected: the check goes to ipify, which is not on your list. Test against the customer system instead.

## Troubleshooting

### "server closed the connection unexpectedly" or a timeout

If `psql` says `server closed the connection unexpectedly`, or a connection to a customer system times out, the VPN is usually down.

Check that the tunnel is up first:

```sh
sudo wg show
```

If nothing is listed, start the VPN with `sudo wg-quick up abtion`, or with `sudo systemctl restart wg-quick@abtion` if you set it up to [start at boot](#start-the-vpn-at-boot-optional). If the tunnel is listed, try the connection again and run `sudo wg show` once more. If there is still no recent handshake, stop and start the tunnel the same way: `sudo wg-quick down abtion` and `sudo wg-quick up abtion`, or `sudo systemctl restart wg-quick@abtion` if it starts at boot.
