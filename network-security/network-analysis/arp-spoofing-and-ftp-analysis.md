# Network Traffic Analysis: ARP Spoofing Indicators and FTP Data Exposure

## 1. Project Overview

This project involved analysing network traffic using Wireshark to identify suspicious network behaviour, investigate FTP activity, and examine information exposed through network communications.

The investigation focused on ARP traffic and FTP communication, including packet inspection and reconstructed TCP streams.

## 2. Objectives

- Identify suspicious ARP activity.
- Investigate FTP authentication and file-transfer activity.
- Examine reconstructed network streams.
- Identify potentially exposed organisational information and credentials.
- Understand the security implications of unencrypted network protocols.

## 3. Tools and Techniques

**Primary tool:** Wireshark

**Techniques used:**
- ARP protocol filtering.
- FTP protocol filtering.
- Packet inspection.
- Follow TCP Stream.
- Stream content searching.
- Identification of FTP file-retrieval commands.

## 4. Investigation and Findings

### 4.1 ARP Traffic Analysis

I began by filtering network traffic using the ARP protocol filter.

During the investigation, I observed a warning indicating that two different MAC addresses were attempting to resolve to the same IP address during ARP broadcasts.

This behaviour was identified as a potential indicator of ARP spoofing, where a malicious device may attempt to associate its MAC address with another device's IP address.

**Security significance:** ARP spoofing can enable an attacker to intercept or manipulate network traffic, potentially facilitating a man-in-the-middle attack.

### 4.2 FTP Traffic Analysis and File Retrieval

I subsequently filtered the captured traffic using FTP.

I identified a packet indicating a successful FTP login. I then used Wireshark's Follow TCP Stream functionality to examine the communication.

The reconstructed stream revealed that a file named `Alevis_Employee_Information_Chart.csv` had been retrieved from the FTP server using the `RETR` command.

The FTP `RETR` command is used to retrieve a file from a server.

**Security significance:** The observed activity demonstrated how FTP traffic can expose file-transfer activity and potentially sensitive organisational information.

### 4.3 Examination of FTP Stream Content

I continued investigating the reconstructed FTP stream by searching for the keyword `borden`.

The search revealed information identifying Borden Danilevich as a member of the Sales Department.

I also searched the stream using the keyword `domain`, which exposed what appeared to be a domain administrator credential.

The credential and any associated authentication details are deliberately omitted from this public report to prevent disclosure of sensitive information.

**Security significance:** This finding demonstrates the risks associated with transmitting sensitive information through unencrypted network protocols. Credentials and organisational information may be exposed to anyone capable of capturing and inspecting the traffic.

## 5. Security Observations

The investigation highlighted several security concerns:

1. **Potential ARP spoofing:** Multiple MAC addresses associated with the same IP address may indicate ARP manipulation.
2. **Unencrypted FTP communication:** FTP traffic can expose authentication information and transferred data.
3. **Sensitive data exposure:** Organisational information was discoverable through reconstructed network streams.
4. **Credential exposure:** An apparent domain administrator credential was visible in the captured traffic.

## 6. Recommended Security Improvements

- Use SFTP or FTPS instead of unencrypted FTP.
- Implement network monitoring to detect suspicious ARP behaviour.
- Consider Dynamic ARP Inspection and DHCP snooping where supported by the network infrastructure.
- Avoid transmitting administrative credentials over unencrypted protocols.
- Apply least-privilege access controls.
- Rotate any credentials confirmed to have been exposed.
- Protect packet captures because they may contain sensitive information.

## 7. Skills Demonstrated

- Network traffic analysis.
- Wireshark packet filtering.
- ARP protocol investigation.
- FTP traffic inspection.
- TCP stream reconstruction.
- Identification of suspicious network behaviour.
- Recognition of credential and data-exposure risks.
- Security analysis and documentation.

## 8. Conclusion

This practical investigation demonstrated how network traffic analysis can reveal suspicious network behaviour, file-transfer activity, and sensitive information exposed through insecure communication protocols.

Using Wireshark, I examined ARP packets, investigated FTP communication, reconstructed TCP streams, and identified security concerns requiring further investigation.

The exercise reinforced the importance of encrypted communication protocols, network monitoring, and protecting sensitive authentication information.

---

*This write-up documents an educational lab investigation. The observations are limited to the packet capture and evidence examined during the exercise. Sensitive credentials and personal information have been excluded from this public version.*


## 9. Investigation Evidence

The following sanitised screenshots illustrate the Wireshark workflow and observations. Network identifiers, employee data, host details, and sensitive search content have been obscured.

### ARP Analysis

![Sanitised ARP analysis](screenshots/arp-analysis.png)

### FTP File Transfer

![Sanitised FTP file transfer](screenshots/ftp-file-transfer.png)

### FTP Stream Inspection

![Sanitised FTP stream inspection](screenshots/ftp-stream-analysis.png)
