---
title: "NeoSTAR iii"
github: "poorlydrawnproot/NeoSTAR-iii"
description: "A replacement system with a custom board which emulates The Weather STAR III's Firmware, crammed into a 1u Server Chassis! These systems will only get older, it is time for a newer, more superior choice, with features suggested by folks with the real deal!"
created_at: "2026-12-07"
total_time: "4.4h"
---

## Late December 7 -> Early December 8: Parts Picking and Placing
I never thought I would be one to pick and choose (pun intended), however it has been a wild goose chase around here to find some of these parts, especially considering the fact I'm a wee lass on the open web! 
Lots to learn about older things, emulating a system is one thing, this is a bit (lies, a lot) more complicated than just an emulator.  
I've settled on cramming in an RP2350B at the core of it all, alongside lots of other fun bits like an rj45 for networking and a BNC jacks for video in and video out. 

![](https://fabricate.hackclub-assets.com/b461161867b6e61ac5e67a5e5cbe69a45524006efafe409b8656f0375bdd390e/image-png/image_f29f3aa2f0f8d655.png)

Is this a good first project? Absolutely not! If I work on smaller projects will I have time to work on this before Fabricate ends? Also no! So my hand is forced and I will just look listen learn and check along the way, after all I'm not the only one who's going to be using this.
**Total time spent: 4.3h**

## December 8 --> mid December 9: Schemes, Schemas and Schematics
I spent a pitifully long amount of time hunting for Through Hole Right Angle LEDs, couldn't find a good stock of them on JLCPCB or LCSC, so regular LEDs it is.
Continued researching these datasheets to make a good Schematic. Turns out i had a few things backward, so this is your reminder to ***READ YOUR DATASHEETS!*** 
A friend of mine recommended this extension called EasyEDA Copilot, it lets you hook an AI agent into your installation of EasyEDA, turns out having a pair of eyes.. digital or not to check your work whenever you need to can be awful helpful. Yes, I am aware of its ability to adjust your PCBs, I explicitly blocked this functionality, it was only used as a referee to check my work. Not that AI is taking my job as a PCB designer any time soon, it attempted to "fix" an issue i had and it completely bugged out EasyEDA and had connections going off the schematic page LOL.. I think my job is pretty secure as of now.
Me and my buddy who has a STAR III was giving me some feedback and some functions they would find to be very useful, those have been added. Turns out they had some really good ideas! So, a local music player, supported by a TF card for the music and a composite output (settled for a TRSS jack for the composite output, grumpy about it but its fine!) 
I learned how I can wire up a relay to make a tone generator for alerts! Using PWM off the RP2350B then wired into a low pass filter for a smoother sound, then into a sound buffer which then blasts out the tone when the relay toggles to make the alert chirps.
![](https://fabricate.hackclub-assets.com/890dd5bdc5e92fd81fc5d786174aa74cd6be17bcef7fa5bfac706e6b31551ff6/image-png/Screenshot%202026-12-09%20132351.png)
I should:tm: have enough leftover GPIO pins (I'm stressing my limits on these pins LOL.. including the planned sensor pack, 10/48 pins are free. God that is insane to think about.
We call it a NeoSTAR because if we called it a STAR (Socket Transponder Addressable Receiver) its too similar to the real name, STAR (Satellite Transponder Addressable Receiver)
Overall, been very busy! 
**Total time spent: 16.7h**
