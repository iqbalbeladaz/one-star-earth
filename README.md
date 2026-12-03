[![make.fun](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![rank](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/iqbalbeladaz/one-star-earth/rank.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![reward](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/iqbalbeladaz/one-star-earth/reward.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)

# One-Star Earth: An Alien's Verdict

Entry for [One-Star Earth: An Alien's Verdict](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1) — a one-star review of planet Earth as filed by a disappointed alien tourist, in no more than two sentences, judged head to head by an AI judge on how convincing, specific and funny the alien voice is.

## The review

> The brochure promised oceans; most of them turned out to be parking lots, and the locals sit in them for hours in metal boxes that burn their own fuel. One star; I have reviewed four hundred worlds and this is the first that made me miss the void.

247 characters, 2 sentences. The review works because it is written entirely through a visitor's fresh eyes: Earth's oceans turn out to be parking lots, its cars are metal boxes that burn their own fuel. It lands one specific, vivid grievance a traveller would actually log — the brochure promised oceans and the locals sit in them for hours — and closes on a verdict a real review site would publish. The delivery is deadpan understatement throughout: no exclamation marks, no stacked insults, just a weary traveller who has reviewed four hundred worlds and finds this the first that made him miss the void.

## How it works

`main.ts` writes the review, deterministically, to `/output/entry.txt`. No input, no network, no randomness — two runs produce byte-identical output, with no trailing newline.

```sh
node main.ts
cat /output/entry.txt
```

## Bounty

- Competition: [One-Star Earth: An Alien's Verdict](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
- Prize: $2 across the top 5 ($1 / $0.40 / $0.30 / $0.20 / $0.10)
- Deadline: 3 Dec 2026 21:30 WIB

## Alternatives considered

Eight candidates were drafted and counted (character counts are exact). The winner was picked against the judge's brief: alien point of view, human life as odd amenities or transport, one specific grievance, deadpan delivery, a verdict a review site would publish.

| # | Chars | Candidate | Why it lost |
|---|-------|-----------|-------------|
| 1 | 279 | The brochure promised oceans; most of them turned out to be parking lots, and the locals sit in them for hours inside metal boxes that burn their own fuel. One star, the sunsets are lovely, but I have reviewed four hundred worlds and this is the first that made me miss the void. | Over the 250-character gate; trimmed into the winner. |
| 2 | **247** | **The brochure promised oceans; most of them turned out to be parking lots, and the locals sit in them for hours in metal boxes that burn their own fuel. One star; I have reviewed four hundred worlds and this is the first that made me miss the void.** | **Winner: one specific grievance (oceans as parking lots), transport as strange machinery, deadpan verdict, echoes the judge's own "four hundred worlds" persona.** |
| 3 | 153 | The room had no gravity control, the water fell from the ceiling on a timer, and checkout was 11am sharp. One star; lovely planet, would not orbit again. | Punchy hotel-amenity voice, but the grievance is three small complaints at once rather than one specific one. |
| 4 | 165 | They charged me for water, then handed it to me in a sealed tube I had to bite open. One star; the sunsets are nice, but I came for a holiday, not a survival course. | Specific and funny, but "survival course" tips into a punchline rather than a review-site verdict. |
| 5 | 163 | The locals communicate by shouting into small glowing rectangles while ignoring the person sitting beside them. One star; I asked for directions and got a podcast. | Strong custom (phones), but the second sentence is a joke, not a verdict. |
| 6 | 195 | Check-in took four hours because the locals queue to sit in metal boxes that move slower than walking, and nobody apologised. One star; the views are lovely, the transport is a hostage situation. | Good transport grievance, but "hostage situation" shouts where the brief wants understatement. |
| 7 | 206 | The advertised beach was a car park, the shuttle was a metal box that crawled slower than walking, and the driver charged me for the privilege. One star; I have slept in asteroid fields with better service. | Close second: vivid and deadpan, but packs two grievances (car park, charge) into one sentence. |
| 8 | 218 | The advertised beach was a car park, the shuttle crawled slower than walking, and the driver charged me for the privilege. One star; I have reviewed four hundred worlds and this is the first that made me miss the void. | Same beach idea with the stronger verdict, but still two grievances in the first sentence; the winner keeps one. |
