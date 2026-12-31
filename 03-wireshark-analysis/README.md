# Lab 03 — Wireshark Packet Analysis

## Objective

Analyze prepared packet captures in Wireshark to understand how network devices discover neighbors, exchange DNS messages, establish TCP connections, and carry HTTP requests and responses.

The focus was on correlating packets and explaining observed behavior from packet fields, rather than identifying protocols by name alone.

## Tools and Capture Files

- Wireshark
- `v6.pcap` — ICMPv6 Neighbor Discovery sample from the [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures) collection
- `ARP.pcapng` — ARP request, reply, and gratuitous ARP sample from the [ARPTrace archive](https://crnetpackets.files.wordpress.com/2015/08/arptrace.zip)
- `dns.cap` — DNS sample from the [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures) collection
- `http.cap` — HTTP/1.1, TCP, and DNS sample from the [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures) collection

The capture files are referenced by source and are not included in this repository.

## ICMPv6 Neighbor Discovery

### Goal

Inspect a Neighbor Solicitation and its Neighbor Advertisement response in `v6.pcap`.

### Filter

```wireshark
icmpv6
```

### Observations

- A Neighbor Solicitation (Type 135) and a Neighbor Advertisement (Type 136) were identified.
- Both messages contained the same Target Address: `fe80::260:97ff:fe07:69ea`.
- The Advertisement had the `Solicited` flag set, indicating that it was sent in response to a solicitation. Its Router flag was also set.
- The response followed the solicitation by approximately 331 microseconds in this capture.

### Conclusion

The matching Target Address and `Solicited` flag support correlating these two packets as a request and its response. These packets alone do not establish whether later application traffic succeeded.

![ICMPv6 capture overview](screenshots/01-icmpv6-capture.png)

![ICMPv6 packet list](screenshots/02-icmpv6-filter.png)

![ICMPv6 Neighbor Discovery packet pair](screenshots/03-icmpv6-neighbor-discovery-details.png)

## ARP Request and Reply

### Goal

Observe how a host learns the Ethernet address associated with a known IPv4 address on the local segment.

### Filter

```wireshark
arp
```

### Observations

- The request asked: `Who has 172.16.2.27? Tell 172.16.2.3`.
- The requester used a broadcast Ethernet destination because it did not yet know the target MAC address.
- The reply advertised an Ethernet address for `172.16.2.27` and was directed back to the requester.
- The capture contained repeated, identical-looking request and reply packets. Some packet timestamps were not in increasing order, so the packet number alone was not treated as a reliable chronology for those repeated packets.
- Five Gratuitous ARP announcements for `192.168.0.120` were also present. They were broadcast announcements from a different sender and were separate from the request for `172.16.2.27`.

### Conclusion

The request shows the IPv4-to-MAC resolution problem: the requester knew the target IPv4 address but had no target MAC address in the ARP request. The reply supplied the mapping. Repeated packets and non-monotonic timestamps were recorded as capture observations; their cause cannot be established from this file alone.

![ARP capture overview](screenshots/05-arp-capture.png)

![ARP request details](screenshots/06-arp-request-details.png)

![ARP reply details](screenshots/07-arp-reply-details.png)

## DNS Query and Response

### Goal

Correlate DNS queries with responses and inspect the records returned by the server.

### Filter

```wireshark
dns
```

### Observations

- In one exchange, the client queried the TXT record for `google.com` with Transaction ID `0x1032`; the response used the same ID.
- The response showed one question, six Answer resource records, no Authority records, and six Additional records.
- In a later exchange, the client queried an A record for `pagead2.googlesyndication.com` using Transaction ID `0x0023`.
- The response arrived approximately 360.518 milliseconds after the query and contained no DNS error.
- Its answer section contained two CNAME records, followed by two A records:
  - `pagead2.googlesyndication.com` → `pagead2.google.com`
  - `pagead2.google.com` → `pagead.google.akadns.net`
  - `pagead.google.akadns.net` → `216.239.59.104`
  - `pagead.google.akadns.net` → `216.239.59.99`

### Conclusion

The Transaction ID linked each response to its query. The A-record lookup returned a CNAME chain before the final IPv4 addresses. TTL values in this capture describe how long those records could be cached at the time of the capture; they are not current DNS data.

![DNS capture overview](screenshots/08-dns-capture.png)

![DNS query and response](screenshots/09-dns-query-response.png)

![DNS answer records](screenshots/15-dns-answer-records.png)

## TCP Connection Establishment

### Goal

Identify the TCP three-way handshake that precedes the HTTP exchange.

### Filter

The SYN packets were located with:

```wireshark
tcp.flags.syn == 1
```

The full connection was then isolated with:

```wireshark
tcp.stream eq 0
```

### Observations

The first TCP stream began with:

1. `145.254.160.237:3372` → `65.208.228.223:80` — SYN
2. `65.208.228.223:80` → `145.254.160.237:3372` — SYN, ACK
3. `145.254.160.237:3372` → `65.208.228.223:80` — ACK

The third packet completed the handshake. The stream contained 34 displayed packets in the 43-packet capture, including later TCP and HTTP traffic.

### Conclusion

The server acknowledged the client's SYN while sending its own SYN. The client's final ACK confirmed receipt, establishing the TCP connection before the HTTP request.

![TCP stream identification](screenshots/10-tcp-stream-index.png)

![TCP three-way handshake](screenshots/12-tcp-handshake.png)

## HTTP Request and Response

### Goal

Inspect the HTTP request sent by the client and the response returned by the server.

### Filter

```wireshark
tcp.stream eq 0 && http
```

### Observations

- The client sent `GET /download.html HTTP/1.1` to `www.ethereal.com` over TCP port 80.
- The server returned `HTTP/1.1 200 OK`.
- The response included `Content-Type: text/html; charset=ISO-8859-1`, `Content-Length: 1807`, and `Connection: Keep-Alive`.
- The visible `\r\n` sequences represent carriage-return and line-feed characters that delimit HTTP header lines. A blank line separates the headers from the message body.

### Conclusion

The HTTP request and response were visible in this capture because the exchange used unencrypted HTTP/1.1. The status code `200` indicated a successful response in the captured exchange.

![HTTP request](screenshots/13-http-request.png)

![HTTP response](screenshots/14-http-response.png)

## Correlating DNS and HTTP

### Goal

Check whether an address returned by DNS was used as the destination of a later HTTP request.

### Filter

```wireshark
http.host contains "pagead2.googlesyndication.com"
```

### Observations

- Frame 18 contained an HTTP GET request with `Host: pagead2.googlesyndication.com`.
- Its destination was `216.239.59.99`, one of the IPv4 addresses returned in the DNS response for that name.
- The request's `Referer` header identified `http://www.ethereal.com/download.html` as the referring page.
- Frame 27 was the response to frame 18. It contained `HTTP/1.1 200 OK` and arrived approximately 971.397 milliseconds after the request.
- The response used gzip content encoding. Its `Content-Length` was 1272 bytes; Wireshark showed 3608 bytes after decompression.
- Wireshark indicated that the response PDU was reassembled from TCP segments in frames 26 and 27.

### Conclusion

The DNS response supplied `216.239.59.99`, and the later HTTP request to the matching Host name used that address as its destination. This links the DNS result to the HTTP exchange in the capture. The response was successful and carried gzip-encoded HTML.

![DNS answer correlated with HTTP request](screenshots/16-dns-http-correlation.png)

## Overall Result

The analysis connected several protocol roles in observed traffic:

- ICMPv6 Neighbor Discovery showed an IPv6 neighbor request and solicited response.
- ARP showed an IPv4-to-Ethernet address resolution request and reply.
- DNS mapped a queried name through CNAME records to IPv4 addresses.
- TCP established a connection with SYN, SYN/ACK, and ACK.
- HTTP carried a GET request and a successful response over the established TCP connection.
- A DNS-derived IPv4 address matched the destination of a later HTTP request for the queried host name.

Only facts visible in the supplied captures were included. Repeated ARP packets and irregular timestamps were noted without assigning an unsupported cause.

## Screenshots

Screenshots marked `deleted` were retained locally as backups and are not part of the published evidence set.

```text
screenshots/
├── 01-icmpv6-capture.png
├── 02-icmpv6-filter.png
├── 03-icmpv6-neighbor-discovery-details.png
├── 05-arp-capture.png
├── 06-arp-request-details.png
├── 07-arp-reply-details.png
├── 08-dns-capture.png
├── 09-dns-query-response.png
├── 10-tcp-stream-index.png
├── 12-tcp-handshake.png
├── 13-http-request.png
├── 14-http-response.png
├── 15-dns-answer-records.png
└── 16-dns-http-correlation.png
```
