# 🤟 ASL Fingerspelling Tutor

A webcam tutor that shows **which finger to fix**, explains mix-ups, then hides the picture so you practise from memory.

**[▶ Try it live]([https://aslfingerspellingtutor-aet6ipwu2yfxfsk6gi7tar.streamlit.app](https://aslfingerspellingtutor-aet6ipwu2yfxfsk6gi7tar.streamlit.app))** 

<!-- Add a screenshot showing a red finger and its correction:
![Tutor correcting a finger](screenshot.png)
-->

## The problem

A picture chart shows what a letter should look like, but not what you're doing wrong. Without feedback, it's easy to repeat a mistake or give up.

## Features

- **12 static letters:** A, B, C, D, F, I, L, O, U, V, W, Y
- **Spell a word** (up to 12 characters) or **practise letters** one at a time
- **Finger-by-finger feedback:** the finger to fix turns red, with a text correction
- **Mix-up explanations**, for example:
  > Looks like U, not V: your index and middle tips are too close. Spread index and middle fingers apart.
- **Copy Mode:** the reference picture and description stay visible
- **Recall Mode:** both start hidden, with a faint picture after 12 seconds without a correct sign
- **Adaptive practice:** letters you struggle with return sooner
- **Word report:** corrections, mix-ups, skips, shape errors and recall stalls
- **Drill my mix-up:** practise a letter you confused
- **Camera off at rest:** the camera runs only while you practise

## Run it

You need Python, a webcam, an internet connection and a recent Streamlit with `st.components.v2`.

```bash
pip install -r requirements.txt
streamlit run tutor.py
```

Allow camera access when the browser asks.

## How to use

1. Choose **Copy** or **Recall** mode.
2. Type a word and press **Spell it**, or press **Practise letters**.
3. Hold each sign steady for about a second.
4. Press **Skip** to move on.

## Practice order

| Result | Returns in Practise letters |
|---|---|
| Needed the picture, or skipped in Recall Mode | After 1 other letter |
| Passed after a correction, or skipped in Copy Mode | After 3 other letters |
| Passed cleanly | Normal rotation |

In the report, a **shape error** is a letter passed after a correction without the picture. A **recall stall** is a letter that needed the picture.

## How it works

1. A Python Streamlit app serves the page.
2. MediaPipe Hand Landmarker finds 21 hand points in your browser.
3. Hand-written JavaScript rules compare distances and angles between those points in 3D, scaled by palm size.

Camera frames are not sent to the Streamlit server or saved.

## User testing

Three beginners with no previous ASL experience tried the tutor.

- With text instructions only, they struggled to stay interested and lost morale after repeated errors.
- After we added a reference picture, we observed that two of the three improved a lot.
- **F** and **A** were the hardest letters.

This was a small, informal test, not proof of learning gains. Mix-up detection was added afterwards.

## Limitations

- Only the 12 letters above are supported.
- One webcam has to estimate depth, so tilted, side-on or hidden fingers can be judged wrongly.
- A recall stall is a proxy: you may remember a letter but struggle to make a shape that passes.
- Practice history is lost when the page reloads.
- The hand-tracking code, model and pictures load from the internet.

## What's next

- Test with more beginners and check recall a day later
- Get feedback from Deaf and fluent ASL signers
- Improve reliability across hand angles and lighting
- Add more letters, including the motion letters J and Z

## Image credits

Reference pictures are from Wikimedia Commons. Their author, wpclipart.com, released them into the public domain.

| Letter | Source file | Author | Licence |
|---|---|---|---|
| A | [Sign language A.svg](https://commons.wikimedia.org/wiki/File:Sign_language_A.svg) | wpclipart.com | Public domain |
| B | [Sign language B.svg](https://commons.wikimedia.org/wiki/File:Sign_language_B.svg) | wpclipart.com | Public domain |
| C | [Sign language C.svg](https://commons.wikimedia.org/wiki/File:Sign_language_C.svg) | wpclipart.com | Public domain |
| D | [Sign language D.svg](https://commons.wikimedia.org/wiki/File:Sign_language_D.svg) | wpclipart.com | Public domain |
| F | [Sign language F.svg](https://commons.wikimedia.org/wiki/File:Sign_language_F.svg) | wpclipart.com | Public domain |
| I | [Sign language I.svg](https://commons.wikimedia.org/wiki/File:Sign_language_I.svg) | wpclipart.com | Public domain |
| L | [Sign language L.svg](https://commons.wikimedia.org/wiki/File:Sign_language_L.svg) | wpclipart.com | Public domain |
| O | [Sign language O.svg](https://commons.wikimedia.org/wiki/File:Sign_language_O.svg) | wpclipart.com | Public domain |
| U | [Sign language U.svg](https://commons.wikimedia.org/wiki/File:Sign_language_U.svg) | wpclipart.com | Public domain |
| V | [Sign language V.svg](https://commons.wikimedia.org/wiki/File:Sign_language_V.svg) | wpclipart.com | Public domain |
| W | [Sign language W.svg](https://commons.wikimedia.org/wiki/File:Sign_language_W.svg) | wpclipart.com | Public domain |
| Y | [Sign language Y.svg](https://commons.wikimedia.org/wiki/File:Sign_language_Y.svg) | wpclipart.com | Public domain |

## AI use disclosure

We used AI assistance (Claude) to write and revise code and documentation. The app recognises signs with MediaPipe hand tracking and hand-written rules, not a generative AI model.
