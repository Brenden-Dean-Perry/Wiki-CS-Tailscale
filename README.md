# Tailscale

A short guide to Tailscale: what it is, how it works, and how to use it for a secure HTTPS connection between your own devices or to a company's private sites.

You don't need a networking background.

## What is it?

At home, your laptop and phone can find each other because they share one Wi-Fi network. Take the phone outside, and it can't reach the laptop anymore.

**Tailscale** gives your devices a private network that isn't tied to a place. You install it on each device and sign in with the same account. From then on they can reach each other from anywhere, as if they were in the same room, and everything between them is encrypted. This private network is called your **tailnet**.

It is a kind of **VPN** (virtual private network), but probably not the kind you have seen advertised. Those send all your internet traffic through a company's server to hide where you are. Tailscale only connects your own devices to each other, and leaves the rest of your internet traffic alone.

## What problem does it solve?

Suppose an app runs on your PC at home, and you want to open it on your phone.

| | Without Tailscale | With Tailscale |
| --- | --- | --- |
| **At home** | `http://192.168.1.50:8000` works, but isn't secure | `https://my-pc.example-tailnet.ts.net` works, and is secure |
| **Away from home** | Doesn't work, unless you open a port in your router to the whole internet | The same address works |
| **Who else can try to connect** | Everyone on your Wi-Fi, or everyone on the internet with an open port | Only devices in your tailnet |

## Why was it created?

The usual answer was a traditional VPN: one central server that all traffic passes through. Someone has to set it up, open it to the internet, hand out keys, and keep it running. If it is far away, everything is slow.

**WireGuard**, a modern and compact encryption protocol, made it practical for devices to connect *directly* instead. But it leaves the bookkeeping to you: every device needs the keys and current address of every other. Tailscale's founders built a service that does that bookkeeping automatically.

## Quick answers

| Question | Answer |
| --- | --- |
| Does it work from anywhere? | **Yes**, wherever both devices have internet and are switched on. [How It Works](docs/01-How-It-Works.md) |
| Who can reach my devices? | Only devices in your tailnet, and people you invite. **Nothing is public** unless you turn on a feature called Funnel. [Access and Security](docs/03-Access-and-Security.md) |
| Can Tailscale read my traffic? | **No.** It is encrypted between your devices, and the keys stay on them |
| Can a company host private sites with it? | **Yes.** Staff can open them from anywhere, and the sites have no public address. [Private Sites for a Company](docs/04-Private-Sites-for-a-Company.md) |
| How is it different from a normal VPN? | It connects devices directly, instead of through one central gateway. [Compared with a VPN](docs/05-Compared-with-a-VPN.md) |
| Is it secure? | Yes, as long as the account you sign in with is well protected. It has limits worth knowing |
| What does it cost? | Free for personal, non-commercial use, for up to 6 users ([pricing](https://tailscale.com/pricing)) |

## A first try

1. Install Tailscale on two devices from [tailscale.com/download](https://tailscale.com/download), and sign in to the same account on both.
2. On a computer, list your devices:

   ```powershell
   tailscale status
   ```

   ```text
   100.101.102.103  my-pc      you@  windows  -
   100.101.102.104  my-phone   you@  iOS      -
   ```

3. Check that they can reach each other:

   ```powershell
   tailscale ping my-phone
   ```

   ```text
   pong from my-phone (100.101.102.104) via 192.168.1.23:41641 in 50ms
   ```

Each device has an address starting with `100.` and a name. Both stay the same wherever the device goes. The end of the last line shows the path: here, straight across the home network.

If Windows doesn't find the command, use its full path: `& "C:\Program Files\Tailscale\tailscale.exe" status`.

## Pages

| Page | What it covers |
| --- | --- |
| 1. [How It Works](docs/01-How-It-Works.md) | Keys, direct and relayed connections, and using it from anywhere |
| 2. [HTTPS Between Your Devices](docs/02-HTTPS-Between-Your-Devices.md) | The main use in this guide: a secure address for an app on your PC |
| 3. [Access and Security](docs/03-Access-and-Security.md) | Who can reach what, and what Tailscale does and doesn't protect |
| 4. [Private Sites for a Company](docs/04-Private-Sites-for-a-Company.md) | How staff reach internal websites from anywhere, and how rules limit who opens what |
| 5. [Compared with a VPN](docs/05-Compared-with-a-VPN.md) | How it differs from a traditional company VPN, and when each fits better |
| 6. [Other Uses](docs/06-Other-Uses.md) | Optional: remote desktop, file transfer, exit nodes, and more |

**In a hurry?** For your own devices, go straight to page 2, then read page 3 before you invite anyone. For a company, read pages 1, 3, 4, and 5.
