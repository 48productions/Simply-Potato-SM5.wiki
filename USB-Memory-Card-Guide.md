
Ever seen one of those pro players plug a flash drive into the cabinet before they play and go "dang, I too want to plug a flash drive into the cabinet"? Well, this is the guide for you!


## What does a USB Memory Card do?

Short version: A lot! Namely, a memory card:

* Saves your high scores for each song
* Saves your options and modifiers, and applies them whenever you play
* Lets you play custom songs and step charts
* Lets you take screenshots of your scores (currently doesn't work in Stepmania 5.3)


***

## Setup

First, let's verify your flash drive is formatted as FAT32 and will work as a memory card:

1. Plug your flash drive into your PC and open the Windows file explorer.
2. Right-click your flash drive and click "Properties"
3. Under the "General" tab, find your flash drive's File system

![Image of the properties of a flash drive in Windows](https://i.imgur.com/A7GXTIb.png)

 * **If your drive's file system is FAT or FAT32, you're good to go! Skip ahead to "Usage"**
 * Other file systems like NTFS will need to be [formatted to FAT32](https://www.wikihow.com/Format-FAT32). exFAT may work but is currently untested.


***

## Usage

Now for the fun part!

1. Before starting a game, plug your flash drive into the USB port on the cabinet.
   * On Idaho's Simply Spud cabinet, this is a USB hub on the left side of the cabinet.
2. Wait for the confirmation bloop and the "Ready" text in the bottom corner of the screen, and press start!
3. Go play! Your profile will be saved after each song under the `StepMania 5.3` folder!


### Change your Display Name

After your set, you can change your display name by going to the `StepMania 5.3` folder on your drive and opening `Editable.ini`.

Note that many of the other options in `Editable.ini` (BirthYear, Weight, etc) are for a fitness mode. Other StepMania themes may use them, but Simply Spud currently doesn't.


### Play Custom Songs

You can load custom songs onto your flash drive to play in Simply Spud! See [[USB Custom Songs Guide]] for more information on how to do this!


### Save Screenshots (currently broken)

On the results screen, press the red Select button (or press both the menu left and right buttons) to take a screenshot of your score.

Screenshots are saved on your drive under `StepMania 5.x/Screenshots/`. Screenshots not saving on StepMania 5.3-based setups (like the Idaho cab) is a known issue.


***

## Troubleshooting

* **Heard an error buzz when plugging your drive in?** - Make sure your flash drive is NOT formatted as NTFS! See the "Setup" section above
* **Screenshots don't save?** - This is a known issue on StepMania 5.3-based setups. I've reported this bug to the developers.
* **Custom steps (edit files) don't load?** - This is a known issue on the Idaho cab, try loading your steps as a custom song instead.
* **Custom songs don't load?** - Check out the [[USB Custom Songs Guide]] page for more information!