[← Tailscale](../README.md) | [Previous: How It Works](01-How-It-Works.md) | [Next: Access and Security →](03-Access-and-Security.md)

# HTTPS Between Your Devices

> **In short:** `tailscale serve` gives an app on your PC a real `https://` address that only your tailnet can open. Your phone trusts it with no extra setup.

## If traffic is already encrypted, why add HTTPS?

Tailscale encrypts everything between your devices, even plain `http://`. But **the browser doesn't know that**. It sees `http://` and treats the page as not secure.

That has real effects. Browsers allow certain features only in a **secure context**, which in practice means HTTPS: the camera and microphone, the clipboard, and **service workers**, which let a web app work offline. An app you want to save to a phone's Home Screen for offline use therefore needs HTTPS, even on a private network.

| Layer | What it protects | Who relies on it |
| --- | --- | --- |
| **WireGuard**, from Tailscale | Traffic from device to device | You |
| **TLS**, the S in HTTPS | Traffic from the browser to the server, and the server's name | The browser |

## Why it is hard without Tailscale

For HTTPS, the server needs a **certificate** from a **certificate authority** (CA) that the browser already trusts. The CA first checks that you control the name. Nobody can prove that they control `192.168.1.50`, because millions of home networks use it. So public CAs don't issue certificates for it.

Tailscale solves this by giving your PC a real name under `ts.net`, which Tailscale controls. It proves this to **Let's Encrypt**, a free public CA, on your behalf. The certificate's private key is created on your PC and stays there.

## Set it up

You need Tailscale on both devices, signed in to the same account. The commands are for PowerShell on Windows. If it doesn't find `tailscale`, write `& "C:\Program Files\Tailscale\tailscale.exe"` in its place.

**1. Turn on certificates, once per tailnet.** Open the [DNS page](https://login.tailscale.com/admin/dns) of the admin console. Check that **MagicDNS** is on. Under **HTTPS Certificates**, choose **Enable HTTPS**.

> **This publishes your device's name.** Every certificate is recorded in public **Certificate Transparency** logs, which exist so that false certificates can be noticed. Anyone can read `my-pc.example-tailnet.ts.net` there. They can't connect with it. If a name gives something away, rename the device first.

**2. Start your app** so that only the PC itself can reach it. If your app is a folder of web files, open PowerShell **in that folder** and use the small server that comes with [Python](https://www.python.org/downloads/):

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

`127.0.0.1` means "this computer only". Without it, everyone on your Wi-Fi could open the app at the PC's local address, around Tailscale.

**3. Give it an address.** In a second window:

```powershell
tailscale serve --bg 8000
```

```text
Available within your tailnet:

https://my-pc.example-tailnet.ts.net/
|-- proxy http://127.0.0.1:8000
```

**4. Open that address** on your phone, with Tailscale on. The first visit can take up to a minute, while the certificate is made.

**5. Test it away from home.** Turn off Wi-Fi on the phone, so that it uses mobile data, and open the address again. The page should still load. This shows that you really reach the PC through Tailscale and not through your home network.

## What happens on each request

```mermaid
sequenceDiagram
    participant P as Phone's browser
    participant T as Tailscale on the PC
    participant A as Your app on port 8000
    P->>T: https request, through the encrypted tunnel
    T->>T: Handle HTTPS with the certificate
    T->>A: Plain http, inside the PC
    A-->>T: The page
    T-->>P: The page, over https
```

Tailscale works as a **reverse proxy**: it answers in front of your app and passes requests on. Your app needs no certificate and no changes. The plain `http` part never leaves the PC.

## Example: a second app on the same PC

Suppose that a notes app now runs on port 8001 as well. Running `tailscale serve --bg 8001` would *replace* the first app, because both would use the same address. Give the second one a port of its own:

```powershell
tailscale serve --bg --https=8443 8001
```

| App | Runs on the PC at | Open it at |
| --- | --- | --- |
| The first | `127.0.0.1:8000` | `https://my-pc.example-tailnet.ts.net` |
| Notes | `127.0.0.1:8001` | `https://my-pc.example-tailnet.ts.net:8443` |

The first address has no number because 443 is the standard port for HTTPS. Browsers treat the two addresses as separate sites, so the apps can't see each other's stored data.

## Manage it

| To do this | Run |
| --- | --- |
| See what is being served | `tailscale serve status` |
| Stop serving the first app | `tailscale serve --https=443 off` |
| Stop serving the second app | `tailscale serve --https=8443 off` |
| Remove everything | `tailscale serve reset` |

**After the PC restarts**, three things have to be true again:

| What | Does it come back by itself? |
| --- | --- |
| The `serve` setting | Yes, because of `--bg` |
| Tailscale's connection | On Windows, only once someone signs in to the PC. To connect before that, click the Tailscale icon near the clock and turn on **Preferences > Run unattended** ([details](https://tailscale.com/kb/1088/run-unattended)) |
| Your app | No. Start it again, or set it to start with Windows |

## Serve or Funnel?

The two commands look alike and do very different things.

| | `tailscale serve` | `tailscale funnel` |
| --- | --- | --- |
| **Who can open it** | Devices in your tailnet | **Anyone on the internet** |
| **The visitor needs Tailscale** | Yes | No |
| **Use it for** | Private apps | Showing something to the public for a while |

`tailscale serve status` tells you which one is active: it says `tailnet only` for a private address.

## When it doesn't work

| What you see | Likely cause | What to do |
| --- | --- | --- |
| The address can't be found | Tailscale is off on the phone, or MagicDNS is off | Switch it on and try again |
| `502 Bad Gateway` | Tailscale is running, but your app isn't | Start the app on the same port |
| `404` | The app answered, but has no such file | Check the address for typing mistakes, and which folder the app serves |
| Small files load, large ones stall | Possibly a poor connection between the devices | Run `tailscale ping my-phone` on the PC. Switch Tailscale off and on again on the phone |
