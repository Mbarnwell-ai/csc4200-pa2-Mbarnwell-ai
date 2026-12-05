# AI Use Disclosure — PA2
## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [X] Yes, as described below.

## 2. Statement (the syllabus form)

> The author acknowledges the utilization of Gemini, a language model
> developed by Google, in the preparation of this assignment. Gemini
> was employed in the following manner(s) within this assignment: debugging etpt.py and transport_etpt.py along with confirming they meet specifications, understanding checksum, Wireshark steps for the capture, checking DI  _[for example:
> explaining RFC 6298; reviewing my window code; debugging a timer;
> suggesting test cases; editing DESIGN.md for clarity]_.

## 3. Log

_One row per substantive interaction, by any team member. Summaries are fine; you do not need to paste
whole conversations, but keep them in case you are asked._

| # | Who | What was asked (summary) | What was used from the answer | What was changed or rejected | How it was checked |
|---|---|---|---|---|---|
| 1 | Maddison Barnwell | Explain checksum order of operations and debug my etpt code and understand Ainslee's transport code | I changed my syntax to work with integers treated as binary strings | After comparing ETP/T specifications with transport code and the make check failing most of the tests, the AI suggested to change snd_next from an increase of 1 to len(payload) and a rcv_next to 1 instead of 0. It was rejected because it did not help and was wrong. Further examination revealed the issue lied in the checksum function: including the HEADER_SIZE in the length when it should have just been length of payload, messing up the transport| It was checked by ETP/T specifications, make check, and talking with Ainslee |
| 2 |Maddison Barnwell | Extensive debugging of etpt and transport_etpt along with checking specifications are meet| Some minor changes were made to make the code completely compliant with ETPT specifications | Some suggestions were unnecessary or wrong for the specifications | The ETPT specifications and PA2 debrief were referenced to confirm specifications or reject additions|
| 3 |Ainslee Davenport | Explaing concepts for the code and logic | I used it to better understand the requirements | Some of the answers were not relevant to the project | I had to check against the brief and specification and the provided template code|
| 4 |Ainslee Davenport | Code review and suggestions when my code was not working correctly | Changes to the code based on the answers, but nothing copy and pasted | Some of the answers were not relevant to the project | I had to check against the brief and specification and the provided template code |

## 4. Where AI-produced material remains

_List each file and function (or document section) that still contains code or
text an AI tool generated, even after you edited it. If none, say none._
I did not copy and paste any code, but I did change my code to match suggestions.
etpt.py
transport_etpt.py

## 5. One thing the AI got wrong — or how you checked it

_Describe one answer, suggestion or piece of code that was wrong, misleading or
did not fit the specification, and how you caught it. If you found nothing wrong,
say so and describe how you checked (a test you ran, the part of the
specification you compared it with). If you did not use AI, describe one thing
you got wrong yourself and how you caught it._
When debugging the etpt file, AI was trying to use TCP specifications instead of ETP/T. So, the tests failed when I ran them with its TCP suggestions, hiding the original reason for the tests failing, the errors in etpt. The AI incorrectly claimed the issue was in the transport when it turns out it was in etpt in how the header size was handled. The length field of checksum header was the length of the payload, not the length of the payload plus header size. The AI was wanting to change some specifications that were right for the ETP/T. It was caught by the make check and fixed by referencing the ETP/T specifications and talking to Ainslee.
