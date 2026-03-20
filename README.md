<div align="center">

<br>

# तू
### dark raag · v0.1

*bhairavi over 808 · music written entirely in code · bengaluru, 3am*

<br>

[![▶ play dark raag](https://img.shields.io/badge/▶%20PLAY%20DARK%20RAAG-d4426a?style=for-the-badge&labelColor=07060d&color=d4426a)](https://shashank03-dev.github.io/dark-raag)

<br>

---

</div>

## // what is this

**Dark Raag** is a music genre I'm building — entirely in code.

no DAW. no piano roll. no plugins.

just JavaScript, a browser, and the Bhairavi scale over an 808 bass.

the sound lives somewhere between Hindi indie folk and phonk. emotionally raw but algorithmically composed. every song is a repo. every change is a commit.

---

## // this song

```
title    : तू (you)
scale    : Bhairavi — C Db Eb F G Ab Bb
tempo    : 68 bpm
layers   : 808 pulse · warm chords · bhairavi lead · soft kick · bell shimmer
reverb   : 7s decay
tools    : Tone.js · Web Audio API
```

---

## // git log

```
a1f0c2  init — bhairavi over 808. sounds like something.
b33d01  added chord pad. less empty now. more like 3am.
c9a4e7  bell shimmer layer. barely audible. that's the point.
d7b2f1  slowed to 68bpm. was rushing before.
e0a133  reverb up to 7s. notes bleed into each other now.
f1c990  this song about someone. you know who.
```

---

## // the genre rules

1. 808 never stops — melody breathes around it
2. Bhairavi scale only — those flat 2nds and 6ths are the soul
3. more silence than sound — space is the emotion
4. one acoustic or human element cuts through every drop
5. tempo between 60–80 bpm — this isn't a banger
6. every track has a field recording layer — rain, traffic, a room
7. commit messages are diary entries, not changelogs

---

## // run it yourself

```bash
git clone https://github.com/shashank03-dev/dark-raag
cd dark-raag
# open index.html in Chrome
# that's it. no npm install. no build step.
```

---

## // fork the song

change one number. make it yours.

```js
// in index.html — these are the only things that matter
Tone.Transport.bpm.value = 68        // make it slower or faster
const melNotes = ['C5', 'Eb5' ...]   // change the melody
gains.bass = new Tone.Volume(2)      // turn the 808 up
```

open a PR. if it hits different, I'll merge it.

---

## // upcoming

- [ ] `tanha.html` — solo 808 + voice
- [ ] `baarish.html` — rain recording + bhairavi
- [ ] `woh-raat.html` — the aggressive one
- [ ] field recording pack for Dark Raag producers

---

<div align="center">

*this song loops like a memory*
*it will sound different tomorrow*

<br>

[listen](https://shashank03-dev.github.io/dark-raag) · [commits](https://github.com/shashank03-dev/dark-raag/commits) · [fork](https://github.com/shashank03-dev/dark-raag/fork)

</div>
