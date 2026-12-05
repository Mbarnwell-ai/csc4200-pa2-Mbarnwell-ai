# AI Use Disclosure — PA2
## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [X] Yes, as described below.

## 2. Statement (the syllabus form)

> The author acknowledges the utilization of Gemini, a language model
> developed by Google, in the preparation of this assignment. Gemini
> was employed in the following manner(s) within this assignment: debugging etpt.py and transport_etpt.py along with confirming they meet specifications, understanding checksum, Wireshark steps for the capture, checking DI, grammar and accuracy on the Design.md, etc.

## 3. Log


| # | Who | What was asked (summary) | What was used from the answer | What was changed or rejected | How it was checked |
|---|---|---|---|---|---|
| 1 | Maddison Barnwell | Explain checksum order of operations and debug my etpt code and understand Ainslee's transport code | I changed my syntax to work with integers treated as binary strings | After comparing ETP/T specifications with transport code and the make check failing most of the tests, the AI suggested to change snd_next from an increase of 1 to len(payload) and a rcv_next to 1 instead of 0. It was rejected because it did not help and was wrong. Further examination revealed the issue lied in the checksum function: including the HEADER_SIZE in the length when it should have just been length of payload, messing up the transport| It was checked by ETP/T specifications, make check, and talking with Ainslee |
| 2 |Maddison Barnwell | Extensive debugging of etpt and transport_etpt along with checking specifications are meet| Some minor changes were made to make the code completely compliant with ETPT specifications | Some suggestions were unnecessary or wrong for the specifications | The ETPT specifications and PA2 debrief were referenced to confirm specifications or reject additions|
| 3 |Ainslee Davenport | Explaing concepts for the code and logic | I used it to better understand the requirements | Some of the answers were not relevant to the project | I had to check against the brief and specification and the provided template code|
| 4 |Ainslee Davenport | Code review and suggestions when my code was not working correctly | Changes to the code based on the answers, but nothing copy and pasted | Some of the answers were not relevant to the project | I had to check against the brief and specification and the provided template code |
| 5 | Maddison Barnwell | Upload the Design.md to check grammar and accuracy| I used its feedback as a grader |  I added more detail to the thin answers when gaps were pointed out | I checked it against the debrief and ETPT specifications |

## 4. Where AI-produced material remains

I did not copy and paste any code, but I did change my code to match suggestions. Thus, etpt.py and transport_etpt.py may contained AI generated code.

## 5. One thing the AI got wrong — or how you checked it

When debugging the etpt file, AI was trying to use TCP specifications instead of ETP/T. So, the tests failed when I ran them with its TCP suggestions, hiding the original reason for the tests failing, the errors in etpt. The AI incorrectly claimed the issue was in the transport when it turns out it was in etpt in how the header size was handled. The length field of checksum header was the length of the payload, not the length of the payload plus header size. The AI was wanting to change some specifications that were right for the ETP/T. It was caught by the make check and fixed by referencing the ETP/T specifications and talking to Ainslee.
