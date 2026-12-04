# Day 3 - Nissens gaveliste 

**Solved**: 4 December 2026

**Category**: Database Analysis

Someone had broken in to Santa's digital gift system to create chaos and send santa off track. The IT department had however managed to recover some of the database before shutting down the system. 

## Investigation

I tried DB Browser for SQLite, but I could not get the file to open, so I chose to use the built-in SQLite3 command-line tool on my MacBook.

```bash
sqlite3 nissens_gaveliste.db
```

I used `.help` to look at the different commands since I don't have any prior experience with SQLite (I have only ever used MySQL). I decided to start with two I recognized: `.tables` and `.schema` to understand the structure of the database.

![Database structure](screenshots/database-structure.png)

The database contained three tables, which were `barn`, `gaver` and `leveringer`, and each containing 312 records.

I was thinking that considering someone was trying to send santa in the wrong direction, that the delivery table could be interesting. Surely if they want him to go to the wrong place, that is the one to mess with. I thought that maybe someone could have left a suspicious instruction in the `beskjed` column. 

```sql
SELECT DISTINCT beskjed FROM leveringer;
```
But unless Santa is particularly afraid of dogs in gardens, nothing seemed too suspicious.

### Investigating the route codes

The next thing I thought stuck out was the route codes. They seemed to be related to Christmas, for example: NIS (nisse), RUD (Rudolf), REI (reinsdyr) and ALV (alv).

But at this point I was a little stuck. I knew some basic SQL, but not enough to know how to properly investigate these patterns. I used Claude to help me explore SQL functions, formulate queries and to understand why I used the queries I used. It is important to me that I actually learn what I am doing and why. I also wanted to examine every result myself, and develop my own hypotheses.

So this introduced me to `SUBSTR()`, which let me examine the prefixes and suffixes of the route codes separately. Aand now I know that a prefix is the beginning of a string, and a suffix is the end of a string. My assumption was that the different parts of the route codes might represent different pieces of information.

I noticed that some combinations looked like altered versions of the ones I had already recognized, like JEL instead of JUL. Thinking about this I had some options, like certain prefixes and suffixes might normally belong together, meaning an unusual combination could mean manipulation. Maybe the normal combinations would occur often, while the manipulated ones occur less - or even just once? And if they do, they probably make up a hidden message.

But how do I investigate this with my lack of SQLite knowledge? This time I did not want AI to help me, it kinda felt like I took the easy route. I used the official SQLite documentation and tried building my own query. I could not get it to work, so I had to admit defeat and ask Claude to help me understand what I was doing wrong.

What did I do wrong you might ask? :D My headspace was in Python still, and I started counting from 0 instead of 1. In Python the first character is at position 0, but SUBSTR() in SQLite starts at 1, so everything was shifted by one. I might also have messed up the GROUP BY.. but I would say lesson learned!say lesson learned!

![Frequency analysis](screenshots/frequency-analysis.png)

But would you look at that! Ten suspicious suffixes, each occurring exactly once.

### Decoding the anomalies

By filtering for both unusual prefixes and suffixes, I identified 12 suspicious deliveries. The last two came from prefixes that only showed up once. I also of course wanted to get these sorted by `ruteplass`, since I suspected the position of the deliveries to be relevant when trying to send Santa off track.

![Sorted anomalies](screenshots/sorted-anomalies.png)

Looking at the unusual combinations, I wanted to see what would happen if I took the altered letter from each one. For example, JEL appeared to be an altered version of JUL, giving me the letter E. Then lookiing at the altered letters in the first four rows, I got K, A, O and S, and the next eight spelled MESTEREN. So could this be the flag?

`PST{KAOSMESTEREN}`

![Flag submission](screenshots/flag-submission.png)

Wohoo! Santa lives to see another Christmas.

## Reflection

I definitely can't take full credit for solving this one. Even though I could navigate the database, do basic queries and come up with my own hypotheses, I needed quite a bit of guidance to have functions explained and formulate queries. I really really want to avoid having to do that in the future, and I will spend time searching documentation and stuff like that in the upcoming ones. My absolute goal with this CTF is to learn and do as much as possible myself. But I did definitely learn a lot, so that was fun. I now know how to use SUBSTR(), GROUP BY and how to do a frequency analysis, which I could not have done a few days ago!

It was also so much easier to identify the unusual values once I had figured out what the normal ones looked like. I am trying to link every task I do to a real life security scenario, and here we could apply the same principle to security log entries: an event happening only once does not necessarily mean it is anything malicious, but it might be a good reason to investigate it further.

I am definitely going to revisit databases later on! Maybe I can check how much I can reproduce without any assistance. I clearly have some more SQL to learn hehe. I will at least have a much better idea of where to start the next time I encounter a suspicious database.

## Tools and methods used

- SQLite3
- Frequency analysis
- Anomaly detection
- Hypothesis testing
- Claude