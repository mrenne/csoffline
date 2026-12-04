---
name: Error Detection
domains: [computer-science, cybersecurity]
student_summary: Messages get scrambled on the way. Adding a few extra bits lets the receiver spot the mistake, and sometimes fix it.
related: [binary, compression]
---

## What's really going on

When bits travel over Wi-Fi, through a cable or onto a disk, some of them can flip from 0 to 1 or
1 to 0. Static, scratches and weak signals all cause errors. To catch them, the sender adds a few
extra bits that summarize the message, like whether each row has an even number of 1s. The
receiver checks the summary. If it doesn't match, something changed on the way, and the receiver
can ask for the message again or, with a clever enough check, fix it on the spot.

## Background

A **parity bit** makes the number of 1s in a group even (or odd). One parity bit can detect a
single flipped bit but not say where it is; parity on both rows and columns can locate and correct
one flipped bit, but two flips in the same row can fool it. **Checksums** and **cyclic redundancy
checks (CRCs)** are stronger checks used in network packets and files, and **error-correcting
codes** such as Hamming and Reed–Solomon codes fix errors without resending: they're why a
scratched CD or a QR code with a smudge still works. Every check adds extra bits, so there is a
trade-off between a shorter message and a safer one.

## Misconceptions

- Digital messages arrive perfectly. Errors happen all the time; checks and resending hide them.
- Error detection and error correction are the same. Detecting that something is wrong is easier
  than knowing exactly what to fix.
- A check proves a message is right. A simple check can miss some errors, like two flipped bits
  that cancel out.
