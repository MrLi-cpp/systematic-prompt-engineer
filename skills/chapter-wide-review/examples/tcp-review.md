# Example: A Panoramic Review of TCP

> This example demonstrates how the `chapter-wide-review` Skill turns a protocol chapter into one connected mental model. It is a teaching sample, not a claim that every textbook organizes TCP identically.

## 1. Start with the big picture

TCP (Transmission Control Protocol) is a transport-layer protocol. Its job is to provide applications with a reliable, ordered byte stream between processes running on different hosts.

The network layer (IP) offers best-effort packet delivery: packets may be lost, duplicated, delayed, or arrive out of order. TCP builds additional mechanisms on top of IP to handle these problems.

A useful analogy is a parcel service:
- IP is the road network that tries to move parcels toward the destination.
- TCP is the shipping service that numbers the contents, tracks acknowledgements, resends missing parts, and regulates how quickly parcels are sent.
- The analogy is limited: TCP is a byte-stream protocol, not a parcel-oriented application protocol. TCP segments are implementation units; applications read and write a continuous byte stream.

## 2. The chapter map

```text
TCP: reliable, ordered, process-to-process byte stream
  ├── Connection management
  │     ├── Three-way handshake
  │     └── Connection termination
  ├── Reliable transmission
  │     ├── Sequence numbers and ACKs
  │     ├── Checksum
  │     ├── Retransmission timeout
  │     └── Fast retransmit
  ├── Flow control
  │     └── Receive window (rwnd)
  ├── Congestion control
  │     ├── Congestion window (cwnd)
  │     ├── Slow start
  │     ├── Congestion avoidance
  │     └── Loss response
  └── Segment format and multiplexing
        ├── Ports and socket pairs
        ├── Header fields
        └── MSS / window / flags
```

These modules answer different questions:
- Handshake: how do both endpoints establish shared connection state?
- Reliability: how does the receiver detect missing data and how does the sender recover?
- Flow control: how does the sender avoid overwhelming the receiver?
- Congestion control: how does the sender avoid overloading the network?
- Header and ports: how are data and connection state represented and delivered to the right process?

## 3. Why TCP needs a three-way handshake

A TCP connection is full-duplex: both endpoints can send data. Before application data is exchanged, the endpoints synchronize their initial sequence numbers and confirm that both directions are reachable.

The classic handshake is:

```text
Client                                      Server
  | -------- SYN, seq = x -----------------> |
  | <--- SYN + ACK, seq = y, ack = x+1 ----- |
  | -------- ACK, ack = y+1 ---------------> |
  |                                           |
  |             Connection established       |
```

Why three messages?
1. The first SYN tells the server the client's initial sequence number.
2. The SYN+ACK acknowledges the client's SYN and provides the server's initial sequence number.
3. The final ACK acknowledges the server's SYN.

A SYN consumes one sequence number, so the acknowledgement is (x+1), not (x). The same applies to the server's SYN.

The handshake is not simply "three messages to say hello"; it synchronizes both directions and helps reject stale connection attempts.

## 4. Sequence numbers and acknowledgements

TCP numbers bytes, not application messages or TCP segments.

If a segment carries 500 bytes beginning at sequence number 1000, then its byte range is 1000 through 1499. If the receiver has obtained all bytes through 1499 in order, it can send:

[
ACK=1500
]

The ACK number means: "the next byte I expect is 1500."

This is cumulative acknowledgement. It does not mean "I received segment number 1500."

### Worked example

A sender transmits:
- Segment A: sequence number 1000, data length 400 bytes
- Segment B: sequence number 1400, data length 300 bytes

If both arrive in order, the receiver's cumulative ACK becomes:

[
1000+400+300=1700
]

If segment B arrives first while A is missing, the receiver cannot advance the cumulative ACK beyond the first missing byte; it continues to acknowledge 1000 (and may send duplicate ACKs).

## 5. Reliability: how TCP recovers from loss

TCP uses several mechanisms together:
- Checksum: detects corruption in the TCP segment.
- Sequence numbers: identify byte positions and help detect gaps or duplicates.
- Acknowledgements: report received data.
- Retransmission timeout (RTO): resends data when acknowledgement does not arrive in time.
- Fast retransmit: commonly retransmits after receiving three duplicate ACKs, without waiting for the RTO.

A checksum detects accidental corruption; it does not provide cryptographic protection against a malicious attacker.

## 6. Flow control is not congestion control

These two ideas are often confused.

| Mechanism | Protects | Main signal |
|---|---|---|
| Flow control | The receiving host | Receive window (rwnd) |
| Congestion control | The network path | Congestion window (cwnd) |

The sender's usable sending window is constrained by both:

[
oxed{SendWindow leq min(rwnd,cwnd)}
]

- (rwnd): how much more data the receiver says it can accept.
- (cwnd): how much data the sender is willing to have outstanding based on perceived network congestion.

Analogy:
- Flow control is a warehouse telling the supplier how much stock space is available.
- Congestion control is the road authority limiting how many trucks may enter a busy highway.

The analogy is only a guide; actual TCP window accounting is in bytes and depends on sequence/ACK state.

## 7. Congestion-control overview

Classic textbook TCP commonly introduces:
- Slow start: the congestion window grows rapidly, approximately exponentially per RTT while in this phase.
- Congestion avoidance: growth becomes approximately linear.
- Loss response: the sender reduces its sending rate/window according to the congestion-control algorithm.

Exact behavior depends on the TCP congestion-control variant and operating-system implementation. Do not assume every modern TCP stack follows one historical textbook state machine in every detail.

## 8. Connection termination

A TCP connection is full-duplex, so each direction is closed independently. A common orderly close uses four segments:

```text
Host A                                      Host B
  | -------- FIN --------------------------> |
  | <------- ACK --------------------------- |
  | <------- FIN --------------------------- |
  | -------- ACK --------------------------> |
```

A FIN consumes one sequence number. The two directions may close at different times, which is why the classic exchange is often shown as four messages. In some circumstances, ACK and FIN can be combined, so four separate segments are not an absolute requirement.

TIME_WAIT allows the endpoint that actively closes to wait long enough for delayed duplicate segments to expire and to retransmit the final ACK if necessary.

## 9. TCP vs UDP

| Dimension | TCP | UDP |
|---|---|---|
| Connection model | Connection-oriented | Connectionless |
| Delivery guarantee | Reliable delivery mechanisms | No built-in reliability guarantee |
| Ordering | Ordered byte stream | Datagram boundaries preserved; no ordering guarantee |
| Flow control | Yes | No built-in TCP-style flow control |
| Congestion control | Yes | No built-in TCP-style congestion control |
| Header size | Minimum 20 bytes | 8 bytes |
| Typical uses | Web connections, file transfer, remote login | DNS queries, real-time media, games, protocols that implement their own control |

UDP is not automatically "faster" in every application. It provides a smaller transport abstraction; the application may need to implement reliability, congestion control, or ordering if required.

## 10. Exam checklist

A learner reviewing TCP should be able to:
- Explain why TCP is needed on top of IP.
- Draw and explain the three-way handshake and orderly close.
- Calculate ACK numbers from byte sequence numbers and payload lengths.
- Distinguish a byte stream from message/datagram delivery.
- Explain checksum, timeout retransmission, and fast retransmit.
- Distinguish flow control ((rwnd)) from congestion control ((cwnd)).
- Explain slow start and congestion avoidance at the level required by the course.
- Compare TCP and UDP without claiming UDP guarantees reliability or TCP preserves application message boundaries.

## 11. Quick self-test

1. A segment starts at sequence number 2400 and carries 600 data bytes. If all bytes arrive in order, what cumulative ACK should the receiver send?
2. Why does a SYN with sequence number (x) normally get acknowledged with (x+1)?
3. What is the difference between (rwnd) and (cwnd)?
4. Why is TCP called a byte-stream protocol?
5. Why can a TCP checksum not replace a cryptographic message authentication mechanism?

### Answer key

1. (2400+600=3000).
2. SYN consumes one sequence number.
3. (rwnd) protects the receiver; (cwnd) protects the network from congestion.
4. TCP exposes ordered bytes to the application, not the original boundaries of individual writes or segments.
5. A checksum detects accidental errors but is not designed to resist deliberate forgery.
