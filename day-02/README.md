# Day 2 - Det glemte passord 

**Solved**: 3 December 2026

**Category**: Logical Reasoning, OSINT


One of my fellow elves had forgotten her password. Luckily, she had left behind a riddle and a collection of 30 words to help her remember it.

I started this one out in good spirit, thinking it couldnt possibly be THAT hard. Well... A couple hours in had me close to ripping my hair out (allegedly). 

## Investigation 

The riddle suggested that the password consisted of five words. It also mentioned three criteria: choosing what naturally comes first, choosing the largest when there is no obvious first place, and using the alphabet if there is still uncertainty.

Looking at the words, I noticed that they could be grouped into colours, planets, chemical elements and constellations. 

My first thought was that five words meant five seperate categories, something that turned out to be quite an unfortunate assumption.

### Categorising the words

So one of the patterns I got hung up on was:

| Category | Number of words |
|---|---:|
| Planets | 8 |
| Rainbow colours | 7 |
| Noble gases | 6 |
| Constellations | 5 |
| Remaining words | 4 |

The remaining words were Hydrogen, Pluto, Karlsvogna and Rosa. 

I also felt like the pattern of 8, 7, 6, 5 and 4 seemed too organised to be a coincidence, so I ended up spending quite alot of time on it. 

My thoughts were that Mercury would be the first in the planet category, since it is the closest to the sun. Then I was thinking Helium as the first noble gas and red as the first colour in the rainbow. And I also identified Svanen as the the largest of the listed constellations.

This left me with Karlsvogna as the longest of the remaining words, so my first attempt was (going for alphabetical order):

`PST{Helium_Karlsvogna_Merkur_Rød_Svanen}`

![Failed submission](screenshots/failed-submission.png)

Apparently not. I tried multiple different combinations, like the words with the most letters first, and the order the words were in in the riddle itself. So naturally the only explanation left was that my words of choice was incorrect. 

I felt confident that it still had to be Helium, the first noble gas by atomic numbers. Merkur, the first planet from the sun. Red, the first colour of the rainbow. And Svanen, the largest constellation. Since Karlsvogna was incorrect I looked at the other words I had classified as "Remaining words", which were Pluto, Hydrogen and Rosa. I tried Hydrogen next as it has the most letters of the three. 

I arranged the words alphabetically and submitted the flag:

`PST{Helium_Hydrogen_Merkur_Rød_Svanen}`

![Flag submission](screenshots/flag-submission.png)

And I genuinely could not believe my eyes, FINALLY! I don't know how many times I read the email trying to look for missing clues. 

I now know significantly more about constellations and noble gases than I expected to learn from a cybersecurity CTF.

## Reflection

I noticed I got really hung up on the categories I created, and I feel lucky that Helium, Merkur, Red and Svanen were correct considering I got so locked in on those words instead of considering other possibilities. I feel like that is something worth being aware of in cybersecurity in general too: imagine investigating a security incident and becoming so convinced of a particular explanation that you start overlooking evidence pointing in another direction. Sometimes the problem might not even be the lack of information, but rather the assumptions we make about the information we already have. 

I would like to say this was a lesson in not overcomplicating things, but I still think this one was a tad complicated hehe.

## Methods used

- Logical reasoning
- Pattern recognition
- Open-source research
- Hypothesis testing
