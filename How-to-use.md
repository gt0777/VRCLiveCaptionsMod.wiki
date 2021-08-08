# UI elements
## QuickMenu tab

The mod adds a new tab to the QuickMenu that looks like this:

![Screenshot of the Live Captions quickmenu tab](https://i.imgur.com/yc1AyzA.png)

Enabling the Killswitch option will immediately stop captioning and try to free resources used by captioning. You can use this if your memory use has grown too high or there are too many players speaking at once and slowing down your game.

Enabling the Range option will enable captions for players close to you. This is an option you may want to enable if you're not in an overly populated world.

Swear filter will remove swear words from live captions.

You may press the + and - buttons to increase or decrease the size of subtitles.


The subsequent buttons are related to the Vosk voice recognition models you have installed. There is only one by default, but if you [choose to install additional models](https://github.com/gt0777/VRCLiveCaptionsMod/wiki/Custom-Models-\(extra-languages\)) you can switch between them here.


## User Info switch

![Screenshot of the High Priority switch](https://i.imgur.com/HMnf4hP.png)

Under the user info section, you will also gain a new toggle for prioritizing specific players in captioning. You may want to enable this for people you're currently conversating with.

---

# How to enable captions

You have two options for enabling captions:

* Enable the Range option in the quick menu caption tab, but this may be a poor idea in dense worlds or when using a custom voice recognition model that's heavy.
* Manually select players you want captioned, and enable the  High Priority setting. They will always be captioned regardless of whether the Range option is enabled or disabled.

# How to disable captions for specific players with Range on

If you have the Range option enabled and you want to stop seeing captions of a player, you may mute them by clicking on Voice Off. This will disable their captions too.


# How to install additional languages

Vosk has voice recognition models on their website for English, Indian English, Chinese, Russian, French, German, Spanish, Portuguese, Greek, Turkish, Vietnamese, Italian, Dutch, Catalan, Arabic, Farsi, Filipino, Ukrainian and Kazakh. [See here how to install them](https://github.com/gt0777/VRCLiveCaptionsMod/wiki/Custom-Models-\(extra-languages\)).


# Overload

If your computer can't keep up with the number of people talking at once, you will begin getting warnings such as this in your console:

![Buffer overflow example](https://i.imgur.com/JLVTdvU.png)

You may want to reduce the number of people being captioned in such a scenario.