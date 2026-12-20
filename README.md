# Reliable Transport Protocol: Go-Back-N over UDP

We built a reliable file transfer on top of UDP in Python. UDP can lose packets and deliver them out of order, so we
added the Go-Back-N (GBN) protocol on top: sequence numbers, cumulative acknowledgements (ACKs), a sliding window of
16 packets and a timeout that resends the whole window. The receiver drops 5% of the packets on purpose to simulate a
lossy network, and the file still arrives complete and in order.

We built it as a team project for the course CIE 447 (Fall 2022).

![Packets sent over time: first transmissions in red, retransmissions in green](docs/images/sender-timeline.jpeg)

## Highlights

- **Go-Back-N sender and receiver** over UDP sockets: a window of 16 packets, cumulative ACKs and a 0.9 s timeout.
- **Our own packet format:** a 2-byte packet ID, a 2-byte file ID, up to 1,024 bytes of data and a 4-byte trailer
  that marks the last packet.
- **Simulated packet loss:** the receiver drops each packet with a probability of 5%.
- **Measurements and plots:** both sides log every packet and ACK, plot them over time with Matplotlib and show a
  summary (time, packets, retransmissions, transfer rate) in a Tkinter message box.
- **Result:** a 503,111-byte image arrived complete and in order in 21.4 s, with 368 retransmissions.

## How it works

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: packets 0 to 15 (one window)
    R-->>S: ACK 0, ACK 1, ...
    Note over S: each new ACK slides the window and sends the next packet
    S-xR: packet n (dropped)
    S->>R: packets n+1, n+2, ...
    R-->>S: ACK n−1 again for every out-of-order packet
    Note over S: no new ACK for 0.9 s: timeout
    S->>R: resend the whole window, starting at packet n
```

**Sender (`Sender.py`)**

1. Reads the file and splits it into segments of 1,024 bytes (the maximum segment size, MSS), each wrapped in a
   packet with a header and a trailer.
2. Sends the first window of 16 packets.
3. Waits for ACKs. An ACK is cumulative: ACK *k* means every packet up to *k* has arrived. Each new ACK moves the
   window forward to start at *k* + 1 and sends the packets that just entered the window. Older, duplicate ACKs are
   ignored.
4. If no ACK arrives for 0.9 s, the socket times out and the sender resends every packet in the window, starting
   from the oldest unacknowledged one. This is the "go back N" step.
5. When every packet is acknowledged, it plots first transmissions and retransmissions over time and shows the
   transfer statistics.

**Receiver (`Reciever.py`)**

1. Listens on UDP port 12000.
2. Drops each arriving packet with a probability of 5% to simulate loss.
3. If the packet is the one it expects next, it writes the data to the output file and ACKs it.
4. If the packet is out of order, it throws it away and ACKs the last in-order packet again.
5. When the packet with the end-of-file trailer arrives, it closes the file, plots the packets and ACKs over time and
   shows its statistics.

![Receiver log: a dropped packet, then out-of-order packets answered with the last correct ACK](docs/images/receiver-log.jpeg)

### Packet format

| Bytes | Field | Contents |
|---|---|---|
| 2 | Packet ID | Sequence number, starting at 0 (little-endian) |
| 2 | File ID | Always 0 in this version |
| up to 1,024 | Data | One segment of the file |
| 4 | Trailer | `0x00000000`, or `0xFFFFFFFF` on the last packet of the file |

A full packet is 1,032 bytes. An ACK is 4 bytes: the packet ID and the file ID of the packet it acknowledges.

## Results

One transfer from our report: a 503,111-byte PNG image with 5% simulated loss.

| | |
|---|---|
| File | 503,111 bytes, split into 492 packets (the last one 335 bytes) |
| Packets sent | 860: 492 first transmissions and 368 retransmissions |
| Packets counted by the receiver | 827 (dropped packets are not counted) |
| Time | 21.4 s |
| Sending rate | 41,414 bytes/s (40.2 packets/s), counting retransmissions |
| File data rate | about 23,500 bytes/s (503,111 bytes in 21.4 s) |
| Received file | 503,111 bytes, the same size as the original, written in order |

![Sender statistics for this transfer](docs/images/sender-summary.jpeg)

**Where the time goes.** 368 is exactly 23 × 16, which matches 23 timeouts that each resent a full window of 16
packets. At 0.9 s per timeout, that is about 20.7 s of the 21.4 s. The plot at the top shows the same pattern: a burst
of packets goes out and is acknowledged within milliseconds, then a lost packet stalls the sender until the timeout.
A timeout based on the measured round-trip time, or Selective Repeat (which resends only the lost packet), would
remove most of this waiting.

## Repository layout

| File | Contents |
|---|---|
| `Sender.py` | The GBN sender |
| `Reciever.py` | The GBN receiver with simulated packet loss (the file name is spelled this way) |
| `Final Report CIE-447.pdf` | Our report: design, the effect of window size, timeout and segment size, screenshots of the run above, legal and social responsibility, and a denial-of-service analysis with proposed defenses |
| `docs/images/` | Screenshots from our report used in this README |

## How to run

Requirements: Python 3 with `matplotlib` and `colorama` (`pip install matplotlib colorama`). Tkinter comes with most
Python installs.

1. In `Sender.py`, set `serverName` to the receiver's IP address (`127.0.0.1` to run both on one machine) and
   `im_name` to the file to send. Put that file next to `Sender.py`.
2. Start the receiver first: `python Reciever.py`.
3. Start the sender: `python Sender.py`.

The receiver saves the file as `image 0.png`. Close each plot window to see the next one and the statistics.

## Known limitations of our design

- **No checksum.** A corrupted packet would be accepted. Our report proposes adding one, together with authentication
  and congestion control.
- **Fixed timeout.** The 0.9 s timeout is far longer than the round-trip time on a local network, so most of the
  transfer time is spent waiting (see [Results](#results)).
- **Go-Back-N resends the whole window** after a single loss, so at 5% loss 368 of the 860 packets sent were
  retransmissions.
- **Only data packets are dropped** by the loss simulation; ACKs never are. There is no closing handshake: the
  receiver stops right after the last packet, so if its last ACK were lost, the sender would keep resending.
- **The sender's statistics need the last packet to go out while the window is full.** A file of 16 packets
  (16 KB) or fewer ends with an error after the transfer, because the end time is never set.
- **Hard-coded settings:** the receiver's IP address and port, the file name, the output name, and a file ID of 0.
- **Packet IDs are 2 bytes,** stored as a character code, so a file can have at most 55,296 packets (about 56 MB).
