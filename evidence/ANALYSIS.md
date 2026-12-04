# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

Profile for team5: one-way delay 30 ms, bottleneck 4000 kbit/s, queue 100. Commit 97b425a7cf (uncommitted changes!). Nothing usual about the runs.

## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms:   30       # one-way delay d from your profile, ms
profile_rate_kbps:  4000       # bottleneck rate R from your profile, kbit/s
d_trans_ms:    2.08            # transmission delay of one full segment, L/R, ms
sw_predicted_kbps:  131.96       # predicted stop-and-wait goodput, kbit/s
w_fill_segments:   29.85        # window that just fills the link, segments
sw_measured_kbps:   119.1       # median goodput at W = 1, loss 0, from your CSV
plateau_kbps:       3512.0       # highest median goodput at loss 0, from your CSV
plateau_window:      64      # the W at which it occurred (on a tie, the smaller W)
```

## Q1. Your segments on the wire

_From your capture, decode the header of the SYN, of the ACK that answers it,
and of the first data segment, field by field (give the frame numbers). Then
verify the first data segment's checksum: show the one's-complement sum of the
eight 16-bit header words with CHECKSUM taken as zero, and combine it with the
payload's sum (your own code may compute that part; say so). Finally: UDP
already has a checksum, so why does ETP-T need its own? (Think about where the
relay sits.)_

frame 1: 01 01 0000 00000000 00000000 0000 fefe  version = 0x01, flag = SYN =0x01, reserved = 0x0000, SEQ = 0x0000, ACK = 0x0000, LENGTH = 0x0000, Checksum = FEFE
frame 2: 01 02 0000 00000001 00000001 0000 fefb  version = 0x01, flag = ACK =0x02, reserved = 0x0000, SEQ = 0x0001, ACK = 0x0001, LENGTH = 0x0000, Checksum = FEFB
frame 3: 01 02 0000 00000001 00000001 0400 4F6B version = 0x01, flag = ACK =0x02, reserved = 0x0000, SEQ = 0x0001, ACK = 0x0001, LENGTH = 0x0400, Checksum = 4F6B
use code to compute, code given in checksum_test
ETP-T needs a checksum to validate its own structure, not only did it arrive intact from the last hop, but from the sender. UDP headers change at the relay because it creates a new UDP connection, allowing for the possibility for the data to be corrupted at the relay. The ETP-T protects the data there, when the UDP checksum does not. It checks at the end points of the connection.

## Q2. The window and the bandwidth-delay product

_Describe your loss-0 curve. Compare it, window by window, with
min(W x stop-and-wait goodput, bottleneck capacity for file data). Where does it
stop growing, and how does that compare with w_fill_segments? Your plateau is
what fraction of the capacity line, and where does the rest go?_
The loss-0 curve grows quickly until w = 32 then slows down and peaks at w = 64 then decreases. It stops growing at w=64.
|w|min(W x 131.96, 3938)|
|1|131.96|
|2|263.92|
|4|527.84|
|8|1055.68|
|16|2111.36|
|32|3938|
|64|3938|
|128|3938|
The loss-0 curve matches the min(W x stop-and-wait goodput, bottleneck capacity for file data) w_fill_segments is 29.85, which is right before it stops growing quickly at 32. Plateau is 89.18% of the capacity line. The rest is lost to headers, traffic delays, and jitters in timing.

## Q3. Stop-and-wait

_Compare sw_measured_kbps with sw_predicted_kbps. Account for the difference:
what does the formula leave out that your real system does?_
Predicted is greater than measured. The difference of 12.86 is from UDP headers, traffic, and ack return delay that the formula leaves out.

## Q4. Loss, Go-Back-N and the queue

_How do 1% and 5% loss change goodput at small and large windows? Why does
Go-Back-N suffer more at large windows? Look at W = 128: what happened even at
loss 0? Use the fwd_dropped_queue and retransmissions columns, and say what a
sender would need to do to avoid it._

The lost at small windows do not affect goodput much, but at large windows it significantly reduces goodput. Go-Back-N suffers more at large windows because by the time it fails to recieve an acknowlegment from the reciever, N data has already been sent and will be discarded so it will need to be sent again. Goodput drops signficiant even at w=128 of 0 loss. Fwd_dropped_queues increases from 0 to a couple dozen when retransmissions get around 130. fw_dropped_queues continues to increase as retransmissions increases past 130. The fwd_dropped_queues cause the increase in retransmissions because the queue fills up and packets are lost. A sender would need to wait longer before sending more information, so it does not send a ton of information that turns out to be discarded since a previous segment was lost. Or similarly with the same effect, send less at a time. In other words, congestion control and packet rate limiting.

## Q5. The timer

_Using the srtt_ms and rto_ms columns, explain how your RTO relates to your round
trip at small windows and at W = 64, and why it changed. What does Karn's rule
protect against? What would happen in your profile with a fixed RTO of 20 ms,
and with a fixed RTO of 2 s?_

RTO is always bigger then srtt at small windows, usually about twice as much as srtt. At w=64 and below both were less than 100 but after w=64, both srtt and rtt doubled from their values previously. The window was bigger than the bottleneck, so queues were filled. As a result, the rtt increased from the first instance to the acknowlegment as they had to wait in queues. Karn's rule protects against inaccurate RTT by not recording repeated transmissions, revealing traffic conditions. Changing the RTO to 20 ms would cause every packet to time out since my RTT is about 60 ms. The RTO of 2 s would not affect much, unless there are really late packets, which would causes delays in retransmitting them, decreasing throughtput/goodput.


