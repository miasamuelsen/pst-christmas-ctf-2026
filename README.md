# PST Christmas CTF 2026

These are my writeups for **PST's Christmas CTF 2026**, where you play an elf officer at NPST (Nordpolar sikkerhetstjeneste) trying to save Christmas, one challenge at a time.

**Progress so far - 6 of 24 challenges solved and documented.**

## Why I am doing this

As a final-year cybersecurity student, I wanted to challenge myself outside of my university assignments and get some more hands-on experience. This is my very first CTF, and I started on December 3rd, right in the middle of exam season. So I decided pretty early on that I would do this at my own pace. I want to be able to come back to these writeups in a few months and still understand what I did and why.

That is also why every writeup includes my thought process along the way, including the wrong turns, failed attempts and assumptions that turned out to be, well, wrong. I also try to link each challenge to a real-life security scenario in my reflections, as I want to understand where and how I could actually apply what I am learning.

## Challenges

> **Spoiler warning** - The writeups include solutions, screenshots and flags.

| Day | Challenge | Category |
| --- | --- | --- |
| 1 | [Julens feilsending](day-01/) | Digital Forensics |
| 2 | [Det glemte passord](day-02/) | Logical Reasoning |
| 3 | [Nissens gaveliste](day-03/) | Database Analysis |
| 4 | [Beis64](day-04/) | Cryptography, Digital Forensics |
| 5 | [Svevra](day-05/) | Web Analysis |
| 6 | [Ute av syne, ute av sinn](day-06/) | Source Code Analysis, Digital Forensics |

## What I have learned so far

- A file extension tells me what someone named a file. The first few bytes can often tell me what it actually is.
- It took me a surprisingly long time to question the categories I had come up with on day 2. I was very attached to that theory hehe.
- On day 3, it was a lot easier to spot unusual route codes once I knew what the normal ones looked like.
- Sometimes all it takes is looking at something from a different angle. Quite literally in the case of day 5.
- The same Git history that saves me when I mess something up can also keep a copy of something I really wish I had never committed.

## Tools I have used so far

- `file`
- ExifTool
- CyberChef
- SQLite3
- `base64` and `gunzip`
- Python
- Git
- Browser Developer Tools
- VS Code

