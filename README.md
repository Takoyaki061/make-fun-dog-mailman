# The Dog Reviews the Mailman

[![make.fun](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![rank](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/Takoyaki061/make-fun-dog-mailman/rank.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![reward](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/Takoyaki061/make-fun-dog-mailman/reward.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)

An entry for the [The Dog Reviews the Mailman](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85) bounty on make.fun: one funny one-line review a dog gives the mailman, under 200 characters, judged head-to-head against other reviews.

## The review

`main.py` writes this to `/output/entry.txt`:

> Five stars for the satchel. One star for the hand that comes out of it empty. I have smelled jerky in there, Gary. I know what you are. Bring tribute.

It is a review in the dog's own accounting: stars for the bag, a star withheld for the empty hand, and then the grievance — the mailman is named (Gary), the dog has smelled jerky in the satchel, and the whole visit is reframed as a failed tribute ceremony. The turn is the last two words, "Bring tribute", a demand, not a complaint. The voice is all dog: smell first, names second, snacks above all. The laugh comes from this dog and this mailman, not from any pun that would fit a stranger.

## How it works

`main.py` (stdlib only, deterministic) holds the review as a constant, checks it against the kit's gate — 1 to 200 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A review that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
