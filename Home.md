VRCLiveCaptionsMod is a VRChat accessibility mod for enabling live captions as people speak.

## Privacy

This mod uses the [open-source Vosk library](https://github.com/alphacep/vosk-api) and its offline models to process speech to text. This is done completely locally on your PC, meaning your conversations stay private and never get logged as a result of using this mod.

However, keep in mind that VRChat uses proprietary libraries from Oculus for features [such as avatar lipsyncing](https://developer.oculus.com/downloads/package/oculus-lipsync-unity/). Your conversations may be getting logged by Oculus or VRChat themselves regardless of your use of this mod. This issue is outside of the scope of VRCLiveCaptionsMod.


## Installation

[Visit this page for instructions on how to install this mod](https://github.com/gt0777/VRCLiveCaptionsMod/wiki/Installation)

## Use

[Visit this page for more information on how to use the mod](https://github.com/gt0777/VRCLiveCaptionsMod/wiki/How-to-use)

## Accuracy of english-light

english-light (vosk-model-small-en-us-0.15, Apache 2.0) is the default model. Unfortunately, it's missing a lot of VRChat lingo. I may try to tackle the challenge of training a custom model in the future, but for now words such as IRL, VRChat, Oculus, Avali are missing.

The live caption accuracy may be worse at first when a new player has joined or when you've just enabled captioning, but it should get better over time as the person speaks more. The session gets reset after about 2 minutes of no activity (no speaking or out of range) to save on memory, or 10 minutes if they're high-priority.

This model was trained on speech from places such as audiobooks, so it'll work best if the other person speaks clearly like an audiobook narrator and avoids making other kinds of noises such as laughing, squeaking, or playing music. It may work better with some voices and accents over others.

Since there's no detection for laughing, applause, music or foreign languages, you may get a bunch of nonsense in such cases. However, if you know which language the other person is speaking you can [install the right language model](https://github.com/gt0777/VRCLiveCaptionsMod/wiki/Custom-Models-\(extra-languages\)) and get captions in that language.

Sadly, it can often mistake words that sound similar (for example, "text to speech" can suddenly become "texas beach"), so don't overly rely on the captions! Especially if the live caption is vulgar or offensive - it may have just misunderstood what was being said!

## Other English models

See the list of models [here](https://alphacephei.com/vosk/models). 

[Find instructions on how to install models here](https://github.com/gt0777/VRCLiveCaptionsMod/wiki/Custom-Models-\(extra-languages\)). 

Over my testing, I found that the [daanzu 129M model](https://alphacephei.com/vosk/models/vosk-model-en-us-daanzu-20200905-lgraph.zip) can be more accurate with more complicated words. You may want to avoid using the Range option with this one as it's more heavy than english-light and it may eat all of your RAM.

There also exists a 580M heavy English model. This model is very heavy though and you'll probably be unable to have more than two or three people active at a time. Over my very limited testing, I noticed a large increase in latency and memory use, but little change in accuracy.

If you try different models, please share your experience in the [#models channel of the Discord server](https://discord.gg/FDGKxVFFB3)!