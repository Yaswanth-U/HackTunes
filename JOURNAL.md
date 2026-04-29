---
title: "Hacktunes"
author: "Yaswanth Uppalapu"
description: "Portable MP3 player using Raspberry Pi Zero"
created_at: "2026-03-20"
---

# April 28: Researched and made Rough BOM

Done initial research about audio in Raspberry Pi Zero
There are about 3 ways in approching this:
1. Using an expensive DAC Board(High quality high cost)
2. Using Midrange DAC Module (Mid quality and low cost)
3. using Native PWM Audio (Crappy audio and High CPU Load)

So, I've decided to use the CJMCU-1334 UDA1334A I2S DAC Audio Stereo Decoder Module. 
The advantages are:
1. 16-20 Bit audio (Most Mp3's are 16-bit, so a bit of headroom for high-quality audio)
2. I2S Connectivity and 96KHz sampling rate(If I have used DAC HAT it has 384kHz sampling rate but it is completely unnessesary as one would tell no difference between both)
3. Stereo analog audio output
4. 
**Total time spent: 1.5 hours**
