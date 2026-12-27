[← Tailscale](../README.md) | [Next: HTTPS Between Your Devices →](02-HTTPS-Between-Your-Devices.md)

# How It Works

> **In short:** a Tailscale server introduces your devices to each other. After that they talk directly, encrypted with keys that never leave them. If a direct path is impossible, a relay passes the encrypted traffic along without being able to read it.

## Two separate jobs

| | Control plane | Data plane |
| --- | --- | --- |
| **What it is** | Tailscale's **coordination server** | The connections between your devices |
| **What it carries** | Who is in the tailnet, their public keys, and the access rules | Your actual traffic: pages, files, video |
| **Who runs it** | Tailscale | Your devices |

It is like a phone book and a phone call. The book tells you how to reach someone, but it isn't on the line when you talk.

## The keys

Tailscale uses **public-key cryptography**. Each device creates a pair of keys:

- The **private key** stays on the device, always.
- The **public key** is shared through the coordination server.

Two devices use their own private key and the other's public key to agree on a secret that only they know. **WireGuard**, the protocol underneath, encrypts everything with it. Tailscale sees only public keys, which aren't enough to read anything. This is **end-to-end encryption**.

```mermaid
sequenceDiagram
    participant A as Phone
    participant C as Coordination server
    participant B as PC
    A->>C: I'm signed in. Here is my public key
    B->>C: I'm signed in. Here is my public key
    C-->>A: The PC's public key, and where to find it
    C-->>B: The phone's public key, and where to find it
    A->>B: Encrypted traffic, directly
    B->>A: Encrypted traffic, directly
```

## Finding a path

The hard part is connecting two devices that both sit behind a router. A router lets traffic *out*, but turns away connections from outside that nobody asked for.

Tailscale uses **NAT traversal**: both devices send to each other at the same moment. Each router then sees outgoing traffic, takes what comes back for the reply, and lets it in. You don't have to change any router settings.

| Path | When it is used | What to expect |
| --- | --- | --- |
| **Direct, same network** | Both devices are at home | Fast. The traffic doesn't leave the house |
| **Direct, over the internet** | You are away, and NAT traversal works | Limited by the two internet connections |
| **Relayed** | A strict network blocks direct connections, or a direct one is still being set up | Slower. Goes through one of Tailscale's **DERP** relays, still encrypted end to end |

`tailscale ping my-phone` shows which one you have. `via DERP(sea)` means that a relay is in use, here in Seattle.

## Can you use it from anywhere?

**Yes.** Your devices keep the same names and addresses at home, on mobile data, in a café, or abroad. Three things have to be true:

1. **Both devices are on.** Tailscale doesn't store your data in a cloud. If the PC sleeps, there is nothing to reach.
2. **Both have internet access**, and Tailscale is connected on both.
3. **The app you want is running** on the other device.

A phone is often harder to reach than a computer, because iOS and Android pause background activity to save power. If a phone doesn't answer, unlock it and open the Tailscale app. Phones also allow only one VPN at a time, so another VPN app has to be off.

## Addresses and names

Every device gets an address between `100.64.0.0` and `100.127.255.255`. The range is reserved for use inside networks, so the public internet can't route to it.

**MagicDNS** adds a name for each device, so you can write `my-pc` instead of a number. The full form, such as `my-pc.example-tailnet.ts.net`, matters on the next page, because a certificate needs a full name.
