---
---

## Overview

Pixel Post grows the Sending and Receiving worksheet into a project about how pictures travel
between computers. The worksheet's two activities stay at its core: partners take turns sending a
picture as 1s and 0s, then as run-length counts, without seeing each other's paper. The project
adds three steps that turn "that was fun" into "that's how my phone works":

- **Mission 3: Count the cost.** Students count the symbols in each message and compare. Then
  they design a picture that makes run-length encoding *longer* than plain bits. Finding where a
  method breaks is the clearest way to understand it.
- **Mission 4: Noise!** Students add parity bits to rows and columns, then find a single flipped
  bit in two practice messages and in a message from their partner.
- **Final project: Pixel Post Relay.** Teams design a 12 × 12 picture and write a protocol card:
  how a row is encoded, how a row ends, and how the receiver checks a packet. They send the picture
  row by row on numbered packet slips. Classmates act as routers who shuffle the packets, and you
  may "lose" one. The receiving team reassembles, asks for missing packets by number, and rebuilds
  the picture using only the packets and the protocol card.

Each step maps to something real: bitmaps, compression formats like PNG, error checks on Wi-Fi and
disks, and packets on the internet. Page 1 of the printable spells out these links for students.

## What changed from the worksheet

- **Both partners send and receive in each mission.** In the worksheet, Partner A sends bits and
  Partner B sends run-length counts, so each student sees only one method from the sender's side.
  In Pixel Post, each partner sends one picture both ways, so both students practice encoding and
  decoding with each method.
- **New pictures with an answer key.** The four pictures (heart, house, rocket, tree) were chosen so
  the comparison in Mission 3 is interesting: the tree compresses very well, the rocket and house
  much less.
- **The grid size is stated.** The bit message tells the sender that the receiver's grid is 8 squares
  wide. In run-length messages, "end of row" means the rest of the row stays white, as in the
  worksheet.
- **The reflection questions are kept**, including "Why do computers use only 1s and 0s?", and new
  questions follow each mission.

## Preparing

- Print page 1 for everyone, page 2 for Partner A and page 3 for Partner B. Seat partners back to
  back, or give them a folder to stand up between them.
- For the final project, print pages 6 and 7 for each team, and pick two students per relay to be
  routers. Routers can rotate between rounds.
- Decide how long to spend. The full project takes three or four 45-minute sessions; Missions 1 and
  2 alone fit one lesson.

## Running the project

**Session 1: Missions 1 and 2 (45 minutes)**

1. **Hook (5 minutes).** Hold up a phone and ask: "When I send a photo, what actually travels
   through the air?" Collect guesses.
2. **Mission 1 (15 minutes).** Partner A sends the heart; Partner B sends the house. Compare papers
   only after both are done.
3. **Mission 2 (15 minutes).** Partner A sends the rocket; Partner B sends the tree.
4. **Reflect (10 minutes).** Use the questions at the bottom of the partner sheets.

**Session 2: Missions 3 and 4 (45 minutes)**

1. **Count the cost (20 minutes).** Pairs fill in the table, then try to break run-length encoding.
   Share a few designs that broke it, and ask what they have in common.
2. **Noise! (25 minutes).** Model parity with one row on the board. Pairs solve the two practice
   messages, then send a 5 × 5 picture with parity while a third student secretly flips one bit.

**Sessions 3 and 4: Pixel Post Relay (60–90 minutes)**

1. **Design (20 minutes).** Teams draw a picture, choose an encoding, and write their protocol card.
   Push for a check on every packet: the number of black squares in the row is a simple one.
2. **Draft and packetize (15 minutes).** Teams encode each row in the draft table, count symbols,
   and copy each row to a packet slip.
3. **Relay (20 minutes).** Routers shuffle packets and pass them on. Quietly remove one packet from
   some relays. Receivers must notice and ask for it by number.
4. **Compare and score (15 minutes).** Teams compare pictures and score with the rubric on page 7.
5. **Debrief (10 minutes).** Use the questions below.

## Things to watch for

- **Off-by-one rows.** In Mission 1, a single missed bit shifts the rest of the picture. This is a
  great moment: ask what a computer could do to prevent it. It sets up Mission 4.
- **The first number is white.** In run-length encoding, a row that starts black begins with 0, as
  the tree's 8th row does ("0, 12"). Students often skip the 0.
- **Counting symbols.** Students may disagree about whether "end of row" or a two-digit number
  counts as one symbol. Let each pair choose, as long as they count both methods the same way.
- **Protocols that only the senders understand.** A protocol card that says "you know, like we
  did" won't work. Have another team read it and ask questions before the relay.
- **Parity on the parity.** The bottom-right square checks both the parity row and the parity
  column. If students are confused, tell them to treat it like any other square in its row.

## Debrief

- Why did the receiver need the rules before the message started? What's the word for those rules?
- When was run-length encoding worse than plain bits? Why?
- Parity bits made every message longer. Why do computers add them anyway?
- What did your team do when a packet was missing? How does the internet handle that?
- If you designed Pixel Post 2.0, what would you change in your protocol?

## Differentiation

- **Grades 3–5:** run Missions 1 and 2 as the worksheet did, then Mission 3's table and question 1.
  For the final project, give teams an 8 × 8 grid and let them send it aloud in rows instead of on
  packet slips.
- **Grades 6–8:** run the whole project. Challenge fast teams to use 2 bits per pixel for four
  shades, or to invent an encoding that beats run-length encoding on their picture.

## Going further

- **Beat run-length.** Some pictures have repeating rows. Can students invent a way to say "same as
  the row above"? That's how some real compression formats work.
- **Color.** Give each team a color code (for example 00 white, 01 red, 10 blue, 11 black) and send a
  4-color picture.
- **Lost in transmission.** Run the relay with the rule that routers may drop any packet without
  saying so. Teams have to design a protocol that notices.
