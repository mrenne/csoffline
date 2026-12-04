---
name: Compression
domains: [computer-science]
student_summary: Making a message shorter without losing what it means, so it takes less time to send and less space to store.
related: [binary, error-detection]
---

## What's really going on

Every picture, song and video is stored as a long message of bits, and long messages take time to
send and space to store. Compression finds patterns in a message and describes them in fewer
symbols. Instead of "white, white, white, white, white", you say "5 white". That's called
run-length encoding, and it's one of the simplest kinds of compression. The receiver has to know
the rules, too, or the shorter message won't make sense.

## Background

**Lossless** compression, like run-length encoding, ZIP files and PNG images, lets the receiver
rebuild the original exactly. **Lossy** compression, like JPEG photos and most streaming video and
audio, makes files much smaller by throwing away detail people are unlikely to notice, so the
original can't be rebuilt exactly. How much a message compresses depends on its patterns: a
picture with large areas of one color compresses well, while a noisy or highly detailed one
barely compresses at all. No lossless method can make every possible message shorter; some
messages always get longer, as an 8 × 8 checkerboard does with run-length encoding.

## Misconceptions

- Compression always makes a file smaller. It depends on the data; a message with no patterns can
  get longer.
- Compressed files are lower quality. Lossless compression loses nothing; only lossy compression
  throws detail away.
- A bigger picture always makes a bigger file. A large picture with simple areas can compress to
  less than a small, busy one.
