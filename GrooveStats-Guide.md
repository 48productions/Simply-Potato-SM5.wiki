## GrooveStats
GrooveStats is an optional extension of your USB profile that allows **global rankings** for select song packs for dance pad players.

**NOTE: This feature is not yet enabled on the Idaho Simply Spud cab!**

---
## Setup
1. Create an account at [https://groovestats.com/](https://groovestats.com/)
2. Under "Profile Options", click "Edit Profile".
3. You need an **API Key** to use GrooveStats! Click the "Generate" button, then **Copy** this key.
4. In the **Simply Spud** folder on your flash drive, open the **GrooveStats.ini** file (or create it if it's not there). Paste this inside the file:

```
[GrooveStats]
ApiKey=xxxxxxxxxx
IsPadPlayer=1
```
5. Replace the `x`s with your **API key** from the GrooveStats website.
6. If you plan to use this profile ONLY on dance pads (and NOT for keyboard/etc play), **ensure IsPadPlayer is set to 1!**

---
## Rivals
Compete with friends! Your **rival's high scores** will show up next to your personal and machine high scores when selecting a song.
1. Under "Profile Options" at [https://groovestats.com/](https://groovestats.com/), click "Edit Profile".
2. Set Rival 1-3 to the usernames of those you want to follow.

---
## Score Submission
**Automatic Submission:** Scores will be automatically submitted to GrooveStats if the cab is online! You MUST have GrooveStats.ini set up for your profile AND IsPadPlayer must be set to 1! Text will appear at the bottom of the results screen to show the status of this.

**Manual Submission:** Cab offline or don't have a USB? Scroll left/right on the results screen until you get the QR code. Scan this code with your phone, and your score will be uploaded!

---
## Gotchas
* Score submission only works on GrooveStats-ranked charts - not all song packs are supported!
  * You can check if a pack is ranked on the GrooveStats website. Online cabs will show ranking status in the high scores list.
* Scores won't count if certain mods are enabled (namely ones that affect the chart, like No Holds, No Hands, etc).
* Scores won't automatically submit if your profile's GrooveStats.ini file does NOT have `IsPadPlayer=1`