[← Tailscale](../README.md) | [Previous: HTTPS Between Your Devices](02-HTTPS-Between-Your-Devices.md) | [Next: Private Sites for a Company →](04-Private-Sites-for-a-Company.md)

# Access and Security

> **In short:** your devices are reachable only from inside your tailnet. By default, everything inside can reach everything else. The account you sign in with is the front door, so protect it well.

## Who can reach your devices?

| Who | Can they connect? |
| --- | --- |
| You, on a device signed in to your tailnet | Yes |
| Someone on the same Wi-Fi | Not through Tailscale. They can still use anything your PC offers on the local network |
| Anyone on the internet | No, unless you turn on **Funnel** |
| A user you invite **to your tailnet** | Yes, and by default to **every device** in it |
| Someone you **share one device** with | Only that device |
| Tailscale, the company | It can't read your traffic. See the limits below |

**Adding a device isn't the same as opening everything on it.** Another device can only connect to programs that are listening for connections, such as a web server, file sharing, or remote desktop. Those keep their own passwords.

## The default is open on the inside

A new tailnet starts with a policy that lets every device reach every other. With only your own devices, that is usually what you want. It stops being harmless when you add other people, or a device you trust less.

You have two ways to limit it:

- **Share a single device** instead of inviting someone into the tailnet. They reach only that device, and by default it can't start connections to theirs.
- **Write access rules.** The **policy file** in the admin console says who may connect to what. This one lets every user reach only their own devices:

```json
{
  "grants": [
    { "src": ["autogroup:member"], "dst": ["autogroup:self"], "ip": ["*"] }
  ]
}
```

| Part | Meaning |
| --- | --- |
| `src` | Who connects. `autogroup:member` is every user in the tailnet |
| `dst` | What they connect to. `autogroup:self` is that same user's own devices |
| `ip` | Which ports. `*` is all of them |

Rules only ever *allow*, and whatever isn't listed is blocked. So this has to **replace** the default rule that allows everything. If you only add it, nothing changes. Older guides use `acls` for this. That still works, but Tailscale recommends **grants** for new rules.

## Is it secure?

The encryption is strong, and nothing has to be opened in your router. The remaining risks are mostly about accounts and devices.

| Risk | What protects you | What you should do |
| --- | --- | --- |
| Someone listens in, on public Wi-Fi for example | End-to-end encryption with WireGuard | Nothing |
| A relay reads your traffic | Relays only pass on encrypted data | Nothing |
| **Someone gets into your sign-in account** | Only that account. They could add a device of their own | Turn on two-step sign-in at Google, Microsoft, Apple, or whichever you use |
| **A device is lost or stolen** | Its screen lock | Remove it on the [Machines](https://login.tailscale.com/admin/machines) page |
| A device has malware | Nothing in Tailscale. It is a trusted member | Keep devices updated, and limit access with rules |
| Tailscale itself is broken into, and adds a device to your tailnet | Nothing by default | **Tailnet Lock** requires that your own devices approve each new one |

Devices also have to sign in again after 180 days by default (**key expiry**), so a forgotten one doesn't keep its access forever. A device that suddenly can't connect may simply need this.

## What Tailscale does know

It can't see *what* you send. To do its job, it does know which devices you have, their names and network addresses, and who owns them. This is **metadata**. If that is too much for your situation, [Headscale](https://headscale.net/) is an independent, open-source coordination server that you run yourself.

## A short checklist

1. Turn on two-step sign-in for the account you use.
2. Start private apps with `--bind 127.0.0.1`, or the equivalent, so that Tailscale is the only way in.
3. Use `serve`, not `funnel`, unless you mean to be public.
4. Share single devices instead of inviting people to the whole tailnet.
5. Now and then, remove devices you no longer use.
