# Day 15: Who Turned Out the Lights?

## Overview

In this exercise, I used Wireshark to examine packet captures and investigate HTTP activity associated with a reported blackout in Wareville. I first worked with a training capture to practise HTTP filtering and stream reconstruction, then examined the blackout capture for suspicious requests and indicators.

## Packet Capture and HTTP Filtering

I opened the packet capture in Wireshark and reviewed the traffic. I then applied an HTTP display filter to narrow the packet list to HTTP requests and responses.

![Initial packet capture in Wireshark](screenshots/01-initial-packet-capture.png)

![HTTP-filtered packet list](screenshots/02-http-filtering.png)

## Following an HTTP Stream

I selected an HTTP packet and used Wireshark's Follow HTTP Stream feature to reconstruct the client-server conversation. This made the HTTP request headers and server response easier to inspect than viewing individual packets in isolation.

![Selecting Follow HTTP Stream](screenshots/03-follow-http-stream.png)

![Reconstructed training HTTP conversation](screenshots/04-training-http-stream.png)

I also filtered the training capture for login-related requests to focus on the authentication exchange.

![Login-related HTTP requests](screenshots/05-login-request-filter.png)

## Investigating the Blackout Capture

In the blackout capture, I identified a POST request to `/admin/blackout`. The request used the `GET-Bandits/1.0` user-agent and included an HTTP Basic Authentication header. The form data contained a shutdown action targeting all zones.

The server returned a successful HTTP response containing a page titled **Wareville Power Grid - Blackout**. The response stated that the grid shutdown was confirmed, the zone was `all`, and the current status was `OFFLINE`.

The authentication material is deliberately obscured in the public screenshots. Basic Authentication credentials should not be exposed in a public portfolio, particularly when carried over unencrypted HTTP.

![Blackout command HTTP stream with authentication value redacted](screenshots/06-blackout-command-stream-redacted.png)

![Basic Authentication credential evidence redacted](screenshots/07-basic-auth-credentials-redacted.png)

## Follow-up Check-in and Evidence

I examined a subsequent request to `/checkin?id=6`. The request used the `GET-Bandits/1.0` user-agent. Its JSON response contained a flag and an acknowledgement status. The flag is fully redacted in the public evidence.

![Check-in response with challenge flag redacted](screenshots/08-checkin-response-flag-redacted.png)

## Findings

- HTTP filtering helped isolate the relevant web traffic from the wider packet capture.
- Following HTTP streams reconstructed complete request-and-response exchanges.
- The blackout capture contained a POST request to `/admin/blackout`.
- The request used the `GET-Bandits/1.0` user-agent and submitted a shutdown action for all zones.
- The server response confirmed the grid shutdown and reported the status as `OFFLINE`.
- A later `/checkin?id=6` request received a JSON acknowledgement response.

## Security Lessons

- HTTP traffic can expose sensitive authentication data because it does not provide transport encryption.
- Basic Authentication is only an encoding mechanism; it is not encryption.
- Sensitive administrative actions should require strong authentication and authorisation, and should be protected by HTTPS.
- Network monitoring and packet analysis can reveal suspicious endpoints, user-agent strings, authentication attempts, and potentially harmful requests.
- Reconstructing streams provides useful context that may not be apparent from individual packets.

## Conclusion

This investigation demonstrated how Wireshark can be used to filter HTTP traffic, reconstruct web conversations, and identify suspicious administrative activity. The blackout capture showed an all-zone shutdown request followed by a server response confirming that the grid was offline.
