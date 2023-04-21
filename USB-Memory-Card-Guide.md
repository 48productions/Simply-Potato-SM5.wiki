_Note: This guide is written for the Simply Spud cab in Idaho - you might need to change some steps for other setups!_

## What does a USB Memory Card do?

Short version: A lot! Namely, a memory card:

* Saves your high scores for each song
* Saves your options and modifiers, and applies them whenever you play
* Lets you play custom songs
* Lets you take screenshots of your scores


***

## Setup

First, let's verify your flash drive is formatted as FAT32 and will work as a memory card:

1. Plug your flash drive into your PC and open the Windows file explorer.
2. Right-click your flash drive and click "Properties"
3. Under the "General" tab, find your flash drive's File system

![Image of the properties of a flash drive in Windows](https://i.imgur.com/A7GXTIb.png)

 * **If your drive's file system is FAT or FAT32, you're good to go! Skip ahead to "Usage"**
 * Other file systems like NTFS or exFAT will need to be [formatted to FAT32](https://www.wikihow.com/Format-FAT32).


***

## Usage

Now for the fun part!

1. **Before starting a game, plug your flash drive into a USB port** on the cab (near the menu buttons).
2. Wait for the confirmation bloop and the "Ready" text in the bottom corner of the screen, and press start!
3. Go play! Your profile will be saved after each song in the `Simply Spud` folder on your drive!


### Change your Display Name

After your set, you can change your **display name** by going to the `Simply Spud` folder on your drive and opening `Editable.ini`.

Note that many of the other options in `Editable.ini` (BirthYear, Weight, etc) are for a fitness mode. Other StepMania themes may use them, but Simply Spud doesn't.


### Play Custom Songs

You can load **custom songs** onto your flash drive to play in Simply Spud! See [[USB Custom Songs Guide]] for more information on how to do this!


### Save Screenshots

On the results screen, **press the red Select button (or press both the menu left and right buttons) to take a screenshot of your score.**

Screenshots are saved on your drive under `Simply Spud/Screenshots/`.


***
## GrooveStats
GrooveStats is an extension of your USB profile that allows **global rankings** for select song packs.

**NOTE: This feature is not yet enabled on the Idaho Simply Spud cab!**

### Setup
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


### Rivals
Compete with friends! Your **rival's high scores** will show up next to your personal and machine high scores when selecting a song.
1. Under "Profile Options" at [https://groovestats.com/](https://groovestats.com/), click "Edit Profile".
2. Set Rival 1-3 to the usernames of those you want to follow.


### Score Submission
To be written.



***

## Troubleshooting

* **Heard an error buzz when plugging your drive in?** - Very large or NTFS/exFAT-formatted drives may not work! See the "Setup" section above.
* **Custom steps (edit files) don't load?** - This is a known issue on the Idaho cab, try loading your steps as a custom song instead.
* **Custom songs don't load?** - Check out the [[USB Custom Songs Guide]] page for more information!