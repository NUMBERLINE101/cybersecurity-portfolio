# Day 20 – Casing the Joint

## Overview

In this Advent of Cyber exercise, I performed network reconnaissance against the Wareville Power Grid training target. I used Nmap to identify exposed services, inspected the web dashboard and its source, investigated an unfamiliar service with Netcat, examined a UDP relay beacon, and used the room's port-knocking mechanism to reach a previously filtered TCP port.

The work demonstrates why enumeration should be methodical: an initial scan provided a starting point, a full TCP scan exposed an additional filtered port, and service-specific investigation revealed more about the target.

## Target

- **Target IP shown in my lab evidence:** `10.112.170.94`
- **Environment:** TryHackMe lab
- **Tools:** Nmap, Netcat (`nc`), web browser

The address is specific to the lab session and may not remain available.

## Investigation

### 1. Initial TCP scan

I began with a default Nmap scan:

```bash
nmap 10.112.170.94
```

The scan reported the host as up and identified these open TCP ports:

| Port | Service reported by Nmap |
|---|---|
| 22/tcp | ssh |
| 80/tcp | http |
| 3000/tcp | ppp |
| 8080/tcp | http-proxy |

This gave me an initial view of the services exposed by the target.

![Initial Nmap scan](screenshots/01-initial-nmap-scan.jpg)

### 2. Full TCP port scan

I then scanned the full TCP port range:

```bash
nmap -p- 10.112.170.94
```

The full scan confirmed the previously identified ports and also showed TCP port `1225` as **filtered**. This was an important lead, the port was not reachable at that stage, but its presence warranted further investigation.

![Full TCP port scan](screenshots/02-full-tcp-port-scan.jpg)

### 3. Web dashboard and source inspection

I opened the web service on port 80 and reached the Wareville Power Grid operations dashboard. I then inspected the page source for information that could guide further enumeration.

The source inspection revealed the grid relay beacon on UDP port `40311`, which I investigated later in the exercise.

![Power-grid dashboard](screenshots/03-power-grid-dashboard.jpg)

![Dashboard source code](screenshots/04-dashboard-source-code.jpg)

### 4. Service and version detection

I used Nmap service/version detection to investigate port `8080`:

```bash
nmap -sV -p 8080 10.112.170.94
```

This provided additional service-identification information beyond the initial port scan.

![Nmap service and version detection](screenshots/05-nmap-service-version-detection.jpg)

### 5. Banner grabbing on port 3000

Port `3000` was not fully identified by the initial scan, so I connected to it with Netcat:

```bash
nc 10.112.170.94 3000
```

The service returned a banner identifying itself as **Techo-Relay v3.1** and describing itself as a crew-only communications daemon. The banner also indicated that the service was not intended for general access.

The screenshot has been redacted to remove the challenge flag.

![Netcat banner from port 3000](screenshots/06-netcat-port-3000-banner-redacted.jpg)

### 6. UDP investigation

Using the beacon information found during source inspection, I performed a UDP scan against port `40311`:

```bash
sudo nmap -sUVC -p 40311 10.112.170.94
```

The UDP scan reported `40311/udp` as open with an unrecognized service fingerprint. Its response identified the Grid Relay Beacon and stated that the control channel was locked, directing me to open TCP port `1225` by knocking in this order: `24`, `12`, `2026`.

![UDP scan of the grid relay beacon](screenshots/07-udp-grid-relay-scan.jpg)

### 7. Port knocking and access confirmation

The earlier full TCP scan had shown port `1225` as filtered. The UDP beacon disclosed the required knocking order: `24`, `12`, `2026`. I sent the knocks with Nmap, then rescanned port `1225`:

```bash
nmap -Pn -p 24 10.112.170.94 && nmap -Pn -n -p 12 10.112.170.94 && nmap -Pn -n -p 2026 10.112.170.94
nmap -p 1225 10.112.170.94
```

After the knocking sequence, Nmap reported `1225/tcp` as **open**. I connected to the port with Netcat:

```bash
nc 10.112.170.94 1225
```

The service returned a message confirming that Techo's relay was unlocked and access had been granted. This verified that the port-knocking step had changed the port's accessibility from filtered to open for my lab session.

The completion flag in the screenshot has been redacted.

![Port-knocking sequence](screenshots/08-port-knocking-sequence.jpg)

![Port 1225 open and relay access confirmed](screenshots/09-port-1225-access-confirmation-redacted.jpg)

## Key takeaways

- A default scan is a useful starting point, but a full TCP port scan can reveal additional services or filtered ports.
- Service/version detection and banner grabbing provide context that a port number alone cannot provide.
- Web source inspection can reveal useful leads for further enumeration, including non-web services.
- TCP and UDP require separate consideration during network reconnaissance.
- Port knocking can control access to a service by requiring a defined sequence before the port becomes reachable.
- I confirmed the result by rescanning port `1225` and connecting to it with Netcat.

## Conclusion

I used a structured enumeration process to move from an initial port scan to service investigation, UDP reconnaissance and port knocking. The final Nmap scan showed TCP port `1225` open, and the Netcat connection returned the relay's access-confirmation message. This completed the lab's objective while providing practical experience with Nmap, Netcat and network service discovery.

---

*This write-up documents my observations from the TryHackMe lab. The screenshots are included as supporting evidence, with challenge flags redacted.*
