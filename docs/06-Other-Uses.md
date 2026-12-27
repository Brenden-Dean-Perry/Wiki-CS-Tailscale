[← Tailscale](../README.md) | [Previous: Compared with a VPN](05-Compared-with-a-VPN.md)

# Other Uses

> **In short:** anything that works between two devices on a home network also works over Tailscale, from anywhere. A few extra features go further.

This page is optional. Each item is a starting point, with a link to the official instructions.

## Everyday uses that need nothing extra

Use the other device's Tailscale name where you would have used its local address.

| To do this | Connect to |
| --- | --- |
| Use your PC's screen from elsewhere | `my-pc`, in a remote desktop app |
| Open files on a home server or NAS (a network storage box) | `\\my-nas` on Windows |
| Watch your own media, or see your cameras | The server's name and port |
| Work on a database without exposing it | `my-server`, in your database tool |
| Play a game that only supports local networks | The host's Tailscale address |

Programs that *search* the network for devices, as many printers and TVs expect, often don't find them this way. Typing the name or address works.

## Extra features

| Feature | What it does | Example |
| --- | --- | --- |
| [Exit node](https://tailscale.com/kb/1103/exit-nodes) | Sends **all** your internet traffic through one of your devices | On hotel Wi-Fi, browse as if you were at home |
| [Subnet router](https://tailscale.com/kb/1019/subnets) | One device passes traffic to others that can't run Tailscale | Reach a printer at home |
| [Taildrop](https://tailscale.com/kb/1106/taildrop) | Sends files between your own devices. Still in testing | Send a photo from an iPhone to a Windows PC |
| [Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh) | Handles sign-in for **SSH**, the standard way to control a computer by text commands | Manage a server without handling SSH keys |
| [Funnel](https://tailscale.com/kb/1223/funnel) | Makes one local app **public** | Show a client a demo that runs on your laptop |
| [Sharing](https://tailscale.com/kb/1084/sharing) | Gives another person access to one device | Let a friend use your game server |

An **exit node** is the closest thing to a commercial VPN. The difference is that your traffic comes out at your own home, so it protects you on untrusted Wi-Fi but doesn't make you anonymous.

With a **subnet router**, the last step, from the router to the printer, isn't encrypted by Tailscale. It crosses your local network as usual.

## When Tailscale isn't the right tool

| You want | Better choice |
| --- | --- |
| A website for the public | A web host |
| To hide your browsing from websites | A commercial VPN or Tor |
| Files that are available when your PC is off | Cloud storage |
| An app that your customers use without installing anything | A public address with a login |
