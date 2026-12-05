# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

_Which file holds the segment codec, which holds the transport, and what calls
what. Where is the one loop that waits for a datagram or a timer? Which state
does a connection keep for sending, and which for receiving?_

The segment codec is in etpt.py. transport_etpt.py holds the transport and calls etpt.py. handle_datagram contains the loop that waits for a datagram or a timer. conn["snd_next"] is sending and conn["rcv_next"] is for receiving.

## 2. Segments and the checksum

_How you build and check a segment. Where the checks of Specification §6.1
happen, and in what order. How you tested your checksum before you trusted it._

Build and check a segment is in etpt.py. The pseudo header is created with checksum field initialized to zero, then it is concatenated with payload and computed for a checksum. The resulting checksum is then used to create the real header, and it is concatenated with the payload, creating the segment. To check a segment, first make sure the datagram is at least longer than a header, if not raise Invalid("short"). Next, check to make sure checksum of datagram is 0; if it is not, raise Invalid("checksum"), which are counted in transport_etpt.py. If both of them passed, then unpack the header and check to make sure version is 1, length of payload is <= MAX_PAYLOAD, and the length of the datagram equals the HEADER_SIZE plus payload length. If one of them is not true, raise Invalid("header"). If it is from an address and port other than the connection’s peer, it is discarded silently in transport_etpt.py. Checksum was tested using the example given in ETP/T specifications, using checksum_test.py file in src.

## 3. The sender: window, timer, Go-Back-N

_How the window opens and slides. When the timer starts, restarts and stops.
What exactly happens on a timeout. What happens to an ACK that is old, repeated
or corrupted._

## 4. The retransmission timeout

_How you compute SRTT, RTTVAR and RTO. Which segments give RTT samples and which
do not (Karn), and how you know. How the RTO behaves after a timeout._

## 5. The receiver

_In-order delivery, cumulative ACKs, and what you do with duplicates and
out-of-order segments (discard or buffer — say which, and why)._

## 6. Opening and closing

_SYN and its ACK; FIN in each direction; the linger. What goes wrong if a SYN,
a FIN or the last ACK is lost, and how your code copes. Name one weakness of
starting every connection at segment 0, and who could exploit it._

## 7. Toward the project

_In the project your PA1 ETP/1 client and server run over this transport. What
already works in both directions, and what you would still have to change? Name
one thing your PA1 code assumed about TCP that ETP-T does differently._

PA1 assumes a SYN-ACK, whereas PA2 just uses SYN and ACK.

## 8. Testing

_What did you test beyond `make check`? How? Name one bug your testing found,
how you found it, and the fix._
The checksum was tested independently with a separate script in src called checksum_test.py that tested the checksum against a verified checksum from the PA2 debrief. Additionally, I ran transport_etpt.py and etpt.py through AI to debug and find edge cases. Sometimes S06 will fail due to jitter caused by calling the sockets and python APIs. We reordered the code to minimize but it could not be completely fixed since it was an environmental bug. However, another timing issue was found and fixed. It happened when sock.settimeout(0) put it in non-blocking mode, so we had to use 0.001 instead for values 0 or below.
