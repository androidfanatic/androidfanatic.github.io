---
title: "How Gemini Diagnosed My Bike's Check Engine Light"
date: 2026-12-08T04:00:00+05:30
draft: false
---

I mostly use AI at a desk. This time it helped with something off the screen: my motorbike's check engine light. A phone video of the light and a chat with Gemini gave my local mechanic enough to fix it.

The check engine light on my Yamaha came on and stayed on. The bike rode normally otherwise.

![Yamaha instrument cluster with the orange check engine light on the left](/img/yamaha-check-engine-light.png)
*The orange engine icon on the left is the check engine light. Source: BikeWale.*

## The mechanic had no scanner

I took the bike to my local mechanic and asked if he had an OBD scanner. He didn't. Neighbourhood mechanics work on bikes from every manufacturer, and most of them don't keep a scanner for each one.

He suggested the official service center. It's far from where I live now, so going there would have cost me a day and a bigger bill.

## Asking Gemini

I asked Gemini about the light first. It told me that the bike can report the fault code itself by blinking the check engine light in a pattern, so a scanner isn't needed to read it.

I filmed the light and uploaded the video. Gemini counted the flashes and read the code as 42, a vehicle speed sensor fault.

Fans of Douglas Adams will know 42 as the answer to life, the universe and everything. In my case it was the answer to a check engine light.

I went back to the same mechanic and asked him to replace the speed sensor on the front wheel. He did, and the light went off. Gemini had done the whole diagnosis.

## The technical side

### What the light means

The check engine light is the MIL (Malfunction Indicator Lamp). On a fuel-injected bike, the ECU (Engine Control Unit) reads its sensors many times a second: throttle position, oxygen, intake air temperature and pressure, engine temperature, crank position and wheel speed. When a reading falls outside its expected range, the ECU stores a DTC (Diagnostic Trouble Code) and switches on the MIL.

OBD (On-Board Diagnostics) is the usual way to read that code. You plug a scanner into the bike and it shows the stored code. Bike manufacturers don't use one common connector or protocol, which is why a general mechanic rarely has the right scanner.

### Blink codes

My Yamaha can also flash the stored code on the MIL. While riding, the light stays on. On many Yamahas it blinks the code only when the bike is standing still, so film it then. The service manual lists the exact conditions for each model.

| Signal | Meaning |
|---|---|
| Long flash | 10 |
| Short flash | 1 |
| Short pause | separates the tens from the ones |
| Long pause | the code is about to repeat |

My bike flashed:

```
▬ ▬ ▬ ▬   (pause)   • •      →   4 × 10 + 2 × 1   =   42
```

Yamaha's service manual maps each code to a fault. Code 42 means the ECU isn't getting a normal signal from the vehicle speed sensor.

### Why I filmed it

Long and short flashes look similar on a small light, and it's easy to lose count when the pattern repeats.

A phone records at about 30 frames per second, so a half-second flash spans roughly 15 frames. On video the difference between long and short flashes is easier to see, and you can rewatch it. Gemini told the long flashes from the short ones, counted them, and matched 42 to the right fault for this bike.

Video AI can miscount fast or similar-looking flashes, so rewatch the clip and count along yourself before buying parts.

### Why a wheel sensor turns on the engine light

The sensor is on the wheel, but the ECU cross-checks its inputs. If the engine is revving and the bike is in gear and moving while the speed sensor reports nothing, one of those inputs is wrong. The ECU logs code 42 and turns on the MIL.

Common causes:

- A dead sensor (my case).
- A broken or corroded wire or connector.
- Dirt or metal debris between the sensor and the toothed ring it reads.
- A bent or damaged ring.

### Clearing the light

After a repair, the ECU checks the sensor again. A speed sensor only produces a signal when the wheel turns, so the warning clears once the bike moves and the ECU sees normal pulses. Mine went off after the new part was in.

The ECU still remembers the fault. On many Yamahas the old code stays stored as history until it's cleared from diagnostic mode or with a scanner.

## Takeaways

- If the check engine light comes on, find out whether your bike reports blink codes before paying for a scanner or a trip to the service center.
- Film the light rather than counting it live.
- A wheel sensor can turn on the engine light even when the engine is fine.
- AI that understands video is good at this kind of decoding. Count along yourself and check the code against your service manual before replacing parts.
