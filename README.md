# PA2 — ETP-T: a Reliable Transport over UDP

**Team:** Maddison Barnwell Mbarnwell-ai CSC 5200  
Ainslee Davenport ARDavenport CSC 4200  
**Language:** Python
**Our profile:** profile for team5: one-way delay 30 ms, bottleneck rate 4000 kbit/s, queue 100 datagrams
**Submitted commit:** _the SHA you paste into Canvas_

## Build and run

```
make build
./etpt-recv --port 7001 --out scratch/copy.bin                     # terminal 1
python3 ~/csc4200-course/project/pa2/etpt_relay.py --listen 7000 \
        --to 127.0.0.1:7001 --profile OWNER                        # terminal 2
./etpt-send --host 127.0.0.1 --port 7000 --file scratch/small.bin --window 16   # terminal 3
```

To use checksum_test.py, make sure you call it from inside the src folder, so python can see it.

## What works and what does not

_Be specific and honest. Paste the `Execution: N / 30 points` and `Build and
repository: N / 10` lines from `make check`. List any test that fails and what
you believe the cause is. Known limitations go here, not in a footnote. An
honest "S10 fails because ..." earns more than silence._
```
ETP-T self-check 1.1 (2026-11-09)  --  /home/student/csc4200-work/csc4200-pa2-Mbarnwell-ai

Sender tests (your etpt-send; a scripted receiver)
  S01  PASS   2 pt  64 KiB through the relay; stats line; ACKs the receiver's FIN
  S02  PASS   2 pt  256 KiB with 5% loss each way
  S03  PASS   2 pt  reordering, jitter and duplicates
  S04  PASS   2 pt  5% corruption each way: corrupted ACKs ignored
  S05  PASS   2 pt  window: reaches exactly W outstanding, never more (W = 4, 32)
  S06  PASS   2 pt  Go-Back-N timeout: resends all outstanding; RTO from samples; backoff
  S07  PASS   1 pt  every segment sent has a valid header and checksum
  S08  PASS   1 pt  empty file
  S09  PASS   1 pt  no receiver: 9 SYNs, then exit 2
  S10  PASS   2 pt  600 ms round trip: RTO adapts (RFC 6298, Karn)
  S11  PASS   1 pt  srtt_ms and rto_ms reflect the real round trip

Receiver tests (your etpt-recv; a scripted stop-and-wait sender)
  R01  PASS   2 pt  64 KiB through the relay; stats line; sends its own FIN
  R02  PASS   2 pt  5% loss and 5% duplicates each way
  R03  PASS   2 pt  10% corruption: every corrupted segment counted, none delivered
  R04  PASS   2 pt  out-of-order and repeated segments: cumulative ACKs
  R05  PASS   1 pt  repeated SYN acknowledged
  R06  PASS   1 pt  FIN retransmitted until ACKed; repeated FIN re-ACKed in linger
  R07  PASS   1 pt  malformed datagrams counted and ignored
  E01  PASS   1 pt  your sender to your receiver: 2% loss, reordering, 4 Mbit/s

Repository (scored by the same rules at grading)
  build 3/3  (assumed: --no-build)
  required files 2/2
  commit history 3/3  (28 commits on 5 day(s))
  transport seam 2/2
  Build and repository: 10 / 10

Evidence and documents
  - measurements.csv: measured with uncommitted changes (allowed, but commit first next time)
  - measurements.csv: full sweep for team5 (72 runs), all intact
  - capture holds 40 valid ETP-T segments, including SYN, data and FIN
  - ANALYSIS.md: every etpt-facts field is filled in (values are checked at grading)

Execution: 30 / 30 points
```
Sometimes S06 will fail due to jitter caused by calling the sockets and python APIs. It passes more often than it fails and Dr. Brown said, "It is possible to have an anomaly on occasion." It could be further minimized by adding a small buffer to absorb OS scheduling jitter, but it was left out since it was not part of the specifications.

## Who did what

_One short paragraph or table per member: what each of you designed, wrote, tested
and measured. Commit under your own name, so the history agrees with this. Every
member must still be able to explain every part._

| Team Member | Contributions |
|---|---|
| Maddison Barnwell | etpt.py code, README, DESIGN Q1,2,& 8, filled in AI_USE sections (except for where Ainslee logged her usage), debugged both files, and ANALYSIS |
| Ainslee Davenport | transport_etpt.py, DESIGN Q3-7, logged AI usage, debugged both files |

## Files

| File | What it is |
|---|---|
| `src/...` | |
| `DESIGN.md` | design document |
| `AI_USE.md` | AI-use disclosure and log |
| `evidence/pa2-capture.pcap` | loopback capture of one transfer through the relay |
| `evidence/measurements.csv` | the full measurement sweep for our profile |
| `evidence/clean_measurements.csv` | the full measurement sweep for our profile with corrected csv viewing|
| `evidence/throughput.svg` | the plot the sweep produced |
| `evidence/ANALYSIS.md` | our analysis |

---

## Authorship statement

Each of us who signs below is an author of this submission. Except where this
README or `AI_USE.md` says otherwise, we wrote, or rewrote and understand, every
part of it — code, documents and evidence — and each of us can explain any line of
it to the instructor or GTA. Each of us is responsible for its correctness,
including any part a generative AI tool helped us produce. Our use of AI tools is
disclosed in full in `AI_USE.md`. The capture and measurements in `evidence/` come
from our own programs, run by us. _Every member signs on a line of their own;
add a line for each member._

**Signed:** Maddison Barnwell  **Date:** 12-4-2026
**Signed:** Ainslee Davenport  **Date:** 12-4-2026
