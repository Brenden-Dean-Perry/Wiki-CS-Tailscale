[← Tailscale](../README.md) | [Previous: Private Sites for a Company](04-Private-Sites-for-a-Company.md) | [Next: Other Uses →](06-Other-Uses.md)

# Compared with a VPN

> **In short:** a traditional VPN sends everyone through one central gateway and into the company's network. Tailscale connects each device directly to the ones it may reach. Both are VPNs. They are just built differently.

## Three things called "VPN"

| | Commercial VPN | Traditional company VPN | Tailscale |
| --- | --- | --- | --- |
| **Purpose** | Hide your address from websites, and your browsing from the local network | Bring remote staff into the company network | Connect chosen devices to each other |
| **You connect to** | A server owned by the VPN company | Your company's gateway | Your own devices |
| **Run by** | The VPN company | Your company's IT team | You, with Tailscale coordinating |

The rest of this page compares the last two.

## The main difference: one gateway, or many direct paths

**Traditional VPN.** Every connection goes to a **gateway**, also called a VPN concentrator, and from there to its destination. This shape is called **hub and spoke**, like a wheel.

```mermaid
flowchart LR
    A[Laptop] --> G[VPN gateway]
    B[Phone] --> G
    G --> S1[Wiki server]
    G --> S2[Payroll server]
```

**Tailscale.** Each device connects straight to the one it needs. This shape is called a **mesh**.

```mermaid
flowchart LR
    A[Laptop] --> S1[Wiki server]
    A --> S2[Payroll server]
    B[Phone] --> S1
```

Suppose that you and the wiki server are both in New York, while the company's gateway is in San Francisco. With the traditional VPN, every page crosses the country twice each way. With a direct connection, it stays in New York.

## Side by side

| | Traditional VPN | Tailscale |
| --- | --- | --- |
| **Path of the traffic** | Always through the gateway | Direct when possible, otherwise through a relay |
| **Open to the internet** | The gateway, so that staff can reach it. It has to be updated quickly when a flaw is found | Nothing of yours |
| **Access once connected** | Often a whole network, unless the company divides it up | Only what the rules allow. The starting rule allows everything, so a company has to change it |
| **If the central part fails** | Remote access stops | Connected devices can generally keep talking. New sign-ins and changes have to wait ([details](https://tailscale.com/kb/1091/what-happens-if-the-coordination-server-is-down)) |
| **Encryption ends** | Usually at the gateway | At the destination device |
| **To set up** | Install and maintain a gateway | Install an app on each device |
| **Devices that can't run it** | Reachable, because the gateway leads into their network | Reachable through a [subnet router](https://tailscale.com/kb/1019/subnets) |
| **You depend on** | Your own equipment, and its maker | Tailscale's service, for coordination |
| **Cost** | The gateway and the work, sometimes with a license per user | A fee per user for companies. Free for personal use |

## What they share

- Both encrypt traffic across networks that you don't trust.
- Both check who you are before letting you in.
- **Neither protects you from an infected device that is allowed in.** Limiting what each device can reach limits the damage, in both.

## Which should you choose?

**A traditional VPN fits better when:**

- a rule or contract says that everything must run on your own equipment
- all traffic has to pass one point, for example to be inspected
- one is already in place, works well, and has a team that looks after it

**Tailscale fits better when:**

- people and servers are spread over many places
- different people need different things, not the whole network
- nobody has time to run a gateway

It doesn't have to be all or nothing. With a subnet router, Tailscale can lead into an existing network, so a company can move over one group at a time.

If you want direct connections without depending on a company, there are two do-it-yourself options. Plain [WireGuard](https://www.wireguard.com/) needs its keys and addresses managed by hand, and [Headscale](https://headscale.net/) replaces Tailscale's coordination server with one that you run.
