# Day 5 - Svevra

**Solved**: 5 December 2026

**Category**: Web Analysis

Some drone enthusiast elves had come across some mysterious flights on a website for drone enthusiasts, and they suspected that someone was trying to fly secrets out of the country.

## Investigation 

I downloaded and opened the zip file: it contained a full copy of the website. It had HTML pages, JavaScript, map tiles and a pretty big `data.js` file. I ran it with a local server (but just clicking the HTML file worked too).

```bash
cd ~/Downloads/svevra
python3 -m http.server
```

Then I opened `http://localhost:8000` in my browser and started looking around.

### Finding a suspect

I understood pretty quickly that it was probably one of the pilots on the page that would be behind this. One in particular stuck out immediately: Ronny Rotor. 

![Ronny Rotor's profile](screenshots/profile.png)

- His bio literally says that rules are more like guidelines.
- He won this week's award for most complaints.
- He was at the top of the leaderboard, but marked as "under review".
- He had 11 flights, while most other pilots had between 1 and 4. And 10 of them were over 120 m.

![Weekly awards](screenshots/awards.png)

![Leaderboard](screenshots/leaderboard.png)

![All pilots](screenshots/all-pilots.png)

At this point I had two theories: either this is way too obvious and he was made to look this guilty as a distraction, or he was actually the guilty one. Either way, I thought his flights seemed like the best place to start, considering the case was about someone trying to FLY secrets out. 

### Checking the flights

I opened the first flight and looked at the 3D view of it. Spinning it around I saw that from one angle it spelled out "prøv igjen" (try again). So I looked at the next one and it said "hahaha", which told me I was in the right place at least. And on the next flight, "Kveldstur over Bjørvika", I switched to the 3D view again and there it was. 

![Flag drawn in 3D](screenshots/flight-3d.png)

`PST{SVEV_HOYT}`

![Flag submission](screenshots/flag-submission.png)

## Reflection

I was so surprised by how fast I found this one, considering how long I had been stuck on a couple of the prior ones. 

I also think it was a cool way of hiding the secret, since it was neither encrypted nor encoded. It was just in plain sight for anyone looking at it from the right angle. In real life, data can also be smuggled out through channels nobody thinks to check, simply because they look completely normal.

## Tools used

- Browser
- `python3 -m http.server`

## Methods used

- Behavioural analysis
- Anomaly detection
- Hypothesis testing