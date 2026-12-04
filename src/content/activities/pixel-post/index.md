---
name: Pixel Post
domain: computer-science
summary: "Send pictures to a partner using only spoken numbers, find shorter ways to send them, catch flipped bits, then invent your own protocol and send a picture across the classroom in packets."
ideas: [binary, compression, error-detection]
activity_type: simulation
audience: both
author:
  name: Mike Renne
  role: designer
  bio: "Mike Renne is a computer science and technology educator."
  link: { label: "LinkedIn", url: "https://www.linkedin.com/in/michaelrenne/" }
group_size: { min: 2, max: 4 }
grouping: [pairs, small-groups, whole-class]
minutes: { min: 45, max: 180 }
prep_minutes: 10
grade_bands: [3-5, 6-8]
materials:
  - "Pencils"
  - "Scissors, for the packet slips"
  - "Optional: a folder or book to hide each partner's paper"
printables:
  - title: "Project overview, partner sheets, four missions, final project, packet slips and answer key"
    file: printables/pixel-post.pdf
    paper: letter
    color: bw
    copies: "Page 1 for each student. Page 2 for Partner A and page 3 for Partner B. Pages 4 and 5 for each pair. Pages 6 and 7 for each final-project team. Page 8 is the answer key."
variants:
  - name: "Just the starter"
    summary: "For a single 45-minute lesson, run only Missions 1 and 2 with the partner sheets, then use Mission 3's questions as the discussion."
    grade_bands: [3-5]
  - name: "Four shades"
    summary: "In the final project, teams use 2 bits per pixel for white, light, dark and black, and work out how much longer the message gets."
    grade_bands: [6-8]
standards: ["MS-SYS-NT-34", "MS-DAT-DC-21", "MS-ALG-PS-03", "MS-PRO-TR-19"]
credits: "Developed by Mike Renne for CS Offline from his Sending and Receiving worksheet, adding compression counting, parity bits, and a final project with protocols and packets."
license: "CC BY-NC-SA 4.0"
license_url: "https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en"
status: published
---

## What you'll do

How does a photo get from one phone to another? It travels as a long message of numbers, and the
phone at the other end rebuilds the picture from that message alone. In this project you'll send
pictures to a partner without letting them see, find shorter ways to send them, and catch errors
on the way. Then you'll invent your own system for sending a picture across the classroom.

## How it works

1. **One bit at a time.** Read a picture aloud to your partner as 1s and 0s. They shade a square for
   every 1.
2. **Say it shorter.** Send a picture as counts instead: "5 white, 2 black". This is called
   **run-length encoding**.
3. **Count the cost.** Which way of sending took fewer symbols? Then try to design a picture that
   breaks run-length encoding.
4. **Noise!** Add **parity bits** so your partner can tell if a bit got flipped on the way, and
   find out exactly which one.
5. **Pixel Post Relay.** Design a picture and write a **protocol**: the rules for how your team
   sends a picture. Send it in numbered **packets** through classmates acting as routers, and see
   if another team can rebuild it.

## Afterward

- Why did the receiver need to know the rules before the message started?
- What kind of picture made the shortest message? What kind made the longest?
- Parity bits make a message longer. Why are they worth it?
- What happened when a packet got lost or arrived out of order?
- Your phone sends photos with millions of pixels. Which of today's ideas do you think it uses?
