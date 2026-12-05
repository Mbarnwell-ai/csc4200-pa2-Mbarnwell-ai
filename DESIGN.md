# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

_Which file holds the segment codec, which holds the transport, and what calls
what. Where is the one loop that waits for a datagram or a timer? Which state
does a connection keep for sending, and which for receiving?_

The segment codec is in etpt.py. transport_etpt.py holds the transport and calls etpt.py. The caller’s loops contains handle_datagram, which waits for a datagram or a timer. conn["snd_next"], is sending and conn["rcv_next"] is for receiving.

## 2. Segments and the checksum

_How you build and check a segment. Where the checks of Specification §6.1
happen, and in what order. How you tested your checksum before you trusted it._

Build and check a segment is in etpt.py. The pseudo header is created with checksum field initialized to zero, then it is concatenated with payload and computed for a checksum. The resulting checksum is then used to create the real header, and it is concatenated with the payload, creating the segment. To check a segment, first make sure the datagram is at least longer than a header, if not raise Invalid("short"). Next, check to make sure checksum of datagram is 0; if it is not, raise Invalid("checksum"), which are counted in transport_etpt.py. If both of them passed, then unpack the header and check to make sure version is 1, length of payload is <= MAX_PAYLOAD, and the length of the datagram equals the HEADER_SIZE plus payload length. If one of them is not true, raise Invalid("header"). If it is from an address and port other than the connection’s peer, it is discarded silently in transport_etpt.py. Checksum was tested using the example given in ETP/T specifications, using checksum_test.py file in src.

## 3. The sender: window, timer, Go-Back-N

_How the window opens and slides. When the timer starts, restarts and stops.
What exactly happens on a timeout. What happens to an ACK that is old, repeated
or corrupted._

The timer starts when the first segment becomes outstanding. Acknowledged segments are removed when an ACK advances base. Timer restarts if anything remains and stops if nothing remains.

What happens on timeout is that the sender retransmits every outstanding segment in sequence order and doubles the RTO, up to the max. 

An ACK that is old, repeated
or corrupted is ignored. 

## 4. The retransmission timeout

_How you compute SRTT, RTTVAR and RTO. Which segments give RTT samples and which
do not (Karn), and how you know. How the RTO behaves after a timeout._

INIT_RTO = 0.5 seconds at the beginning. First sample, R: SRTT = R and RTTVAR = R/2
Later samples: Update RTTVAR = 3/4 * RTTVAR + 1/4 * |SRTT − R|, then SRTT = 7/8 * SRTT + 1/8 * R

To get the RTT samples, record the send time for each segment. If it was never retransmitted, compute the sample as ACK arrival time − segment send time.

It samples only the segment immediately below an ACK that advances the base, and skips a segment marked retransmitted, following Karn’s rule, which is skip it if it was retransmitted, because you can’t tell which transmission the ACK confirms.

After a timeout, RTO doubles up to MAX_RTO and retry limit is checked before retransmission.

## 5. The receiver

_In-order delivery, cumulative ACKs, and what you do with duplicates and
out-of-order segments (discard or buffer — say which, and why)._

In-order delivery: If a segment’s sequence number equals rcv_next, the receiver appends its payload to receive_buffer and advances rcv_next.

Cumulative ACKs: After each sequence-consuming segment, the receiver sends a pure ACK carrying the current rcv_next, which is the next sequence number it expects.

Duplicates: If the sequence number is below rcv_next, the receiver counts the segment as a duplicate, does not deliver its payload again, and ACKs the current rcv_next. 

Out-of-order segments: If the sequence number is above rcv_next, the receiver counts and discards the segment instead of buffering it, then ACKs rcv_next. This is Go-Back-N. The cumulative ACK tells the sender which segment is still missing, then the sender retransmits outstanding segments after timeout.

## 6. Opening and closing

_SYN and its ACK; FIN in each direction; the linger. What goes wrong if a SYN,
a FIN or the last ACK is lost, and how your code copes. Name one weakness of
starting every connection at segment 0, and who could exploit it._

The connector sends SYN at sequence 0 and retransmits it if it gets no acknowledgment. The acceptor replies with a pure ACK carrying ACK 1. Each endpoint sends FIN after its data is acknowledged. After its FIN is acknowledged and the peer’s FIN arrives, the endpoint handles incoming datagrams for linger seconds before releasing the connection.

If the SYN is lost, the connector’s timer expires and it retransmits the SYN.

If a FIN is lost, the sender times out and retransmits it while it is outstanding.

If the last ACK is lost, the sender retransmits the FIN. The receiver sees it is a duplicate and ACKs it again.

One weakness of starting every connection at segment 0 is that a delayed packet from an earlier connection looks the same as one in the current connection based on sequence numbers. An attacker who can inject datagrams could exploit this numbering pattern. 

## 7. Toward the project

_In the project your PA1 ETP/1 client and server run over this transport. What
already works in both directions, and what you would still have to change? Name
one thing your PA1 code assumed about TCP that ETP-T does differently._

What already works in both directions is that ETP-T supports the operations that PA1 ETP/1 uses, such as send_all() and recv_exact().

What would still have to change is replacing TCP transport implementation and update the build to use ETP-T.

PA1 assumes a SYN-ACK, whereas PA2 just uses SYN and ACK.

## 8. Testing

_What did you test beyond `make check`? How? Name one bug your testing found,
how you found it, and the fix._
The checksum was tested independently with a separate script in src called checksum_test.py that tested the checksum against a verified checksum from the PA2 debrief. Additionally, I ran transport_etpt.py and etpt.py through AI to debug and find edge cases. Sometimes S06 will fail due to jitter caused by calling the sockets and python APIs. We reordered the code to minimize but it could not be completely fixed since it was an environmental bug. However, another timing issue was found and fixed. It happened when sock.settimeout(0) put it in non-blocking mode, so we had to use 0.001 instead for values 0 or below.
