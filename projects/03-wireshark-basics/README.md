# Lab 03 — Wireshark Orientation

**Scenario:** Security Intern at Kilele Pay (a fictional Nairobi mobile-payments fintech). Ticket: capture 60 seconds of my own browsing in Wireshark and learn to find DNS, HTTP, HTTPS and ARP traffic using five display filters.
**Environment:** Windows workstation, Wireshark capturing on the Wi-Fi interface
**Traffic generated:** visits to http://neverssl.com (plain HTTP) and https://wikipedia.org (HTTPS)

---

## Bottom line

I captured 60 seconds of my own browsing on my Windows workstation over Wi-Fi while visiting neverssl.com (HTTP) and wikipedia.org (HTTPS). I can now use Wireshark display filters to find DNS lookups, HTTP and HTTPS connections, and ARP requests.

## What I learned

- With HTTP, the request was readable in plain text: the site name, the page requested (`GET /`) and the server's reply (`200 OK`).
- With HTTPS, the page content was encrypted by TLS and unreadable, but the site name was still visible through SNI (Server Name Indication).
- DNS lookups go only between my workstation and my DNS server (the home router), never to the website itself.
- ARP stays on the local network and turns an IP address into a MAC address. It appears rarely because answers are cached.
- The capture also contained TCP, UDP, TLS and QUIC traffic.

## How I know

| Filter | What it showed |
|---|---|
| `dns` | "Standard query" and "Standard query response" lines between my IP and the router, including both site names |
| `http` | `GET / HTTP/1.1` sent to a public IP; `Host: neverssl.com` readable in the packet details; reply `HTTP/1.1 200 OK` |
| `tcp.port==443` | TCP and TLSv1.2/1.3 traffic; Client Hello (SNI = wikipedia.org); page content shown only as "Encrypted Application Data" |
| `arp` | 6 of 3,348 packets, all between local 192.168.x.x addresses ("Who has … ? Tell …") |
| `ip.addr==<my IP>` | 3,337 of 3,348 packets involved my workstation; ARP did not appear because it has no IP header |

## What next

- Filter `udp.port==443` to see QUIC (HTTP/3) traffic, which `tcp.port==443` does not show.
- Identify the background applications behind the other SNI names in the capture.

## Key takeaways

- HTTPS hides what you said, not who you talked to: IP addresses and the site name (SNI) stay visible.
- Wireshark labels HTTPS traffic as TLS, because HTTPS is HTTP inside a TLS layer.
- DNS turns a name into an IP; ARP turns an IP into a MAC.

*Note: the capture file itself is kept private because it is a record of my browsing.*
