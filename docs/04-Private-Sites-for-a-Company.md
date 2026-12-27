[← Tailscale](../README.md) | [Previous: Access and Security](03-Access-and-Security.md) | [Next: Compared with a VPN →](05-Compared-with-a-VPN.md)

# Private Sites for a Company

> **In short:** a company can run internal websites that have no public address at all. Staff open them from anywhere, and rules decide who reaches which one.

## The problem

Most companies have websites that only staff should see: a wiki, a dashboard, a test version of the product, a payroll tool. People also want to open them from home, or while traveling.

| Approach | What an outsider finds |
| --- | --- |
| **Public address with a login page** | The login page. They can try passwords, or look for a flaw in the software |
| **Private site over Tailscale** | Nothing. There is no public address to connect to |

It is the difference between a locked door on the street and a door inside a building that strangers can't enter. A login on the site itself is still a good idea. It is now the second lock, not the only one.

## How it is set up

It is the method from [HTTPS Between Your Devices](02-HTTPS-Between-Your-Devices.md), with servers in place of your PC and staff in place of your phone.

```mermaid
flowchart LR
    A[Ana, at home] --> W
    B[Ben, traveling] --> W
    A --> P
    subgraph S["Company servers, no public address"]
        W[Wiki]
        P[Payroll]
    end
```

1. **Staff sign in with their work account.** Tailscale uses the company's existing **identity provider**, the system that already manages staff accounts, such as Microsoft Entra ID, Google Workspace, or Okta. There is no extra password.
2. **Each server joins the tailnet and gets a tag.** A **tag**, such as `tag:wiki`, says what a machine is for. A tagged machine belongs to the company, not to the person who set it up.
3. **Rules connect people to tags.**
4. **Each site gets an address** with `tailscale serve`.

## Example: everyone reads the wiki, only finance opens payroll

```json
{
  "groups": {
    "group:finance": ["ana@example.com"]
  },
  "tagOwners": {
    "tag:wiki": ["autogroup:admin"],
    "tag:payroll": ["autogroup:admin"]
  },
  "grants": [
    { "src": ["autogroup:member"], "dst": ["tag:wiki"], "ip": ["tcp:443"] },
    { "src": ["group:finance"], "dst": ["tag:payroll"], "ip": ["tcp:443"] }
  ]
}
```

`tagOwners` says who may give a machine each tag. The two grants then open port 443, the one for HTTPS, and nothing else on those servers. As on the previous page, these rules have to replace the starting rule that allows everything.

| Who | Wiki | Payroll |
| --- | --- | --- |
| Ana, in finance | Opens | Opens |
| Ben, in sales | Opens | Can't connect |
| Someone outside the company | Can't connect | Can't connect |

Ben doesn't get a "no access" page from payroll. His computer simply can't connect to it. This follows the principle of **least privilege**: everyone gets the access they need, and no more.

## What larger companies add

| Need | Feature |
| --- | --- |
| Reach servers or printers that can't run Tailscale | A [subnet router](https://tailscale.com/kb/1019/subnets) passes traffic to them |
| Give a site a name of its own, and run it on several servers | [Tailscale Services](https://tailscale.com/kb/1552/tailscale-services) |
| Close access automatically when someone leaves | [User provisioning](https://tailscale.com/kb/1290/user-group-provisioning) follows the identity provider |
| Allow only approved or up-to-date computers | [Device approval](https://tailscale.com/kb/1099/device-approval) and [device posture](https://tailscale.com/kb/1288/device-posture) |
| Let the site know who is visiting | `serve` adds the visitor's name and login to each request ([details](https://tailscale.com/kb/1312/serve)) |

Some of these need a paid plan. The free plan is for non-commercial use, so a company needs a paid one in any case ([pricing](https://tailscale.com/pricing)).

## When it doesn't fit

- **The site is for customers.** They won't install Tailscale to visit it. Use a public site with a login.
- **Staff use computers where they can't install software.** They have no way in.
