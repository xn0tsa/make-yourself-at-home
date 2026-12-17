# The whole story, explained to someone who has never met a login token

*A company sold 37.6 million lights and kettles that you switch on from an app. The app carried one key that opened every account on the platform. A friend asked me to look at the app's privacy settings, and it turned into 37 findings and one very empty kettle. Here is what happened, without the jargon.*

This is the short version. The full write-up with every finding, the evidence and the vendor's response is in [README.md](README.md).

---

## First, what is Govee?

Govee is the brand behind the RGB LED strips you keep seeing on Amazon — TV backlights, rope lights, curtain lights — and, under the name GoveeLife, a line of small appliances: kettles, space heaters, humidifiers, ice makers. All of it is controlled from one phone app, Govee Home, through one cloud. Counting the accounts I could see: **14.8 million accounts and 37.6 million devices**.

The word to keep in mind is *one*. One app. One cloud. One way of deciding who is allowed to do what.

## What's a login token?

When you sign in, the server hands your phone a short note: *"the bearer is account number X, until Thursday."* From then on the phone shows that note instead of your password, over and over, for every request.

A note like that only works if it can't be forged, so the server signs it. And a signature only means something if the signing stamp is a secret the server keeps to itself.

**Govee's stamp was printed inside the app.** Not "recoverable with effort" — printed in it, identically, in every copy of the app ever installed on every phone. And it was so short and so obvious that a dictionary with one word in it finds it.

That is finding 1, and it is the one all the others hang from.

## So what can you do with the stamp?

Write your own note. *"The bearer is account number 5,000,001."* Sign it with the stamp. The server says: of course, come in.

Account numbers turned out to be small and sequential, so you don't have to discover anyone's number — you count up. And the server went one step further than the stamp required: a note naming an account number that didn't exist yet was accepted too, and an empty account was created for it on the spot. The server didn't just hold the door for a stranger. It made the guest bed.

## The door with no lock

Finding 2 doesn't need the stamp at all.

Forgot your password? The app emails you a **four-digit code**. Four digits means ten thousand possibilities. The sign-up flow locks after two wrong codes. The reset flow did not lock at all.

I tried **9,801 wrong codes against my own account**, slowly and on purpose. The system's reaction, 9,801 times, was "have another go". The only limit was on how many reset emails it would send per day — a limit on postage, not on guessing. With somebody's email address, ten thousand tries at a polite pace is under two hours.

It locks now. I checked.

## "I'll vouch for him"

Once the server believes you are whoever your note says, the next question is whether it checks that the thing you ask for is *yours*. Mostly, it did not.

You show a valid note and ask for account number Y's device list. The server hands it over: the names of their devices, the name of their WiFi, which room each lamp is in, the layout of their home, the history of their sensors. You ask for their automations ("turn the porch light on at sunset") and it lets you read them, change them, delete them, run them.

Picture a hotel where the desk clerk never compares your key to the room number. Ask for the key to 4172 and you get it. Ask for the guest in 4172's mail and it is handed over.

That is findings 11 to 21 in one paragraph. And since the app can do everything a lamp can do, so could the note: on, off, colour, brightness, and — on the light walls — write whatever text you like across somebody's living room.

## It isn't just light strips

The most common Govee device is a **smart bulb** — nearly 8 million of them. Then 7.5 million LED strips, 3.9 million TV backlights, 2.4 million lamps. So far, so "lighting brand".

Then the catalogue keeps going: **1.55 million smart plugs** (whatever is plugged into them becomes remote-controlled too), **5.7 million sensors** reporting temperature, humidity and motion, 831,775 ceiling lights, 421,960 car lights, **282,680 heaters**, 281,833 humidifiers and dehumidifiers, 243,753 air purifiers, 117,923 fans, **82,550 kettles**, **64,560 ice makers**, **4,844 smart water timers** — and, further down the list, star projectors, aroma diffusers, a rice cooker and a smart jump rope.

All of it answers to the same cloud, the same app, and until November 5 the same stamp. **865,566 accounts** own at least one machine that heats, boils, humidifies, purifies, ventilates or freezes. The bulb is the prank. The kettle is the problem.

## The night of the wall

Before the timer, there was the evening. In the house of a journalist friend who had agreed to the test — she was watching on her own camera — I sent the app's own commands from a laptop: off, on, a colour. The lights on the wall went **blue**. Brightness up, brightness down. After each command the light reported its own state back: the device itself saying which colour it was showing. Nothing was installed on the lights. They were taking orders from the cloud, as designed, from someone the cloud had no reason to trust.

In between, the account's message feed kept up a commentary of its own: 14 status updates in five minutes, the house describing its evening to whoever was listening.

Then the wall itself spelled out three words: **I SEE YOU**.

## The tap

Then the same thing worked on a device that isn't a light at all. Sean Hollister, a colleague of the first journalist, agreed to the test on his **Govee Smart Water Timer** — the gadget that screws onto an outdoor tap and opens the water on a schedule. Same commands as the app, from my laptop. It obeyed.

A light that listens to a stranger is a nuisance. A tap that listens to a stranger is water where nobody is watching. There are 4,844 of them in the catalogue.

## 02:54

I wanted to know whether this stayed on paper or actually moved hardware. So, on a lamp that is mine, I planted a timer in Govee's own cloud scheduler: *switch this lamp off at 02:54*.

At 02:54, on the minute, the lamp went off. I was not connected. Nobody was. The instruction was parked in the cloud, waiting, the way a scheduled email waits. It leaves nothing on the lamp to detect, and the lamp's owner is never shown it, because it lives in somebody else's account.

The lamp was mine and the other account belonged to a journalist who had agreed to the test. Against a stranger's lamp it needs nothing from anyone.

## The address book (findings 22 and 23)

Two of the things the server hands out deserve their own heading.

One function, meant to email you your own sensor data, would say the owner's **email address** out loud in its answer. Combined with counting account numbers upwards, that gave a directory of **14.8 million accounts and 14.7 million email addresses**.

And the "switch the lights on at sunset" feature stores the **coordinates of your home**, to about a metre, along with the city and timezone. I recovered stored home coordinates for **399,025 accounts**. To switch a lamp on at dusk, a server needs to know when dusk is. It does not need to know which house the lamp is in.

## The kettle

This is the part where I stop being clever.

A kettle you can switch on from anywhere in the world needs to ask one question before it boils: *is there water in me?* It didn't ask. The cloud switches it on regardless.

Saying so was not enough, so on October 12 I measured it — with the consent of a journalist friend whose kettle it is, outdoors, empty, a camera on it the whole time, and a kill-switch of mine ready to cut the power the moment a dry-heating phase passed 90 seconds.

- The kettle does have a dry-boil protection. It tripped after about 38 seconds. Credit where due.
- But the protection **re-arms by itself after three to five minutes**, and the remote switch-on works again. A latch that resets itself on a timer is not a latch; it is a delay.
- Over **18 cycles**, the kettle was still on past 90 seconds in **8 of them**, and each time it was **my kill-switch that stopped it, not the kettle**. Twice, the WiFi module stopped answering around those moments — and the WiFi is also the only way to switch it off from far away.

Govee's engineers could not reproduce the pattern in more than ten of their own runs. Their explanation may account for part of what I logged: the cloud reports only "on" or "off", never the temperature of the element, so my records cannot tell a missed protection from a "keep warm" hold. We agreed the kettle goes back to their lab rather than repeating the hazardous runs. So read "8 out of 18" as what my log recorded, not as a verdict on the hardware.

Since November 19 the cloud limits repeated switch-on commands, and the dry-boil lockout lasts an hour instead of 30 seconds.

## What was fixed

Every finding in the write-up is marked resolved in Govee's remediation tracker of December 14. I re-tested two of the fixes myself: forged notes are now refused, and the reset path locks after two wrong codes.

Govee's team deserves the credit here: the first reply took a nudge, but once they were moving the root cause was fixed three days after they received the full report, and they paid a $26,900 bounty. It is roughly how coordinated disclosure is supposed to go.

Worth saying too: the parts of their system that *were* built carefully held. The device message broker refused everything it should have refused, every time I tried. The problem was never the lock on the vault. It was the desk handing out keys.

## What you should do

- **Sharing:** open each device's sharing settings and remove any account you don't recognise. A share is control of the device.
- **Automations:** delete any you didn't create.
- **Alexa, Google, IFTTT:** unlink the ones you don't use.
- **Your email:** use a unique address for the account.
- **A Govee Smart Water Timer:** check its schedules and who it's shared with. A valve that opens on command is worth the ten seconds.
- **A GoveeLife kettle:** don't leave it empty, plugged in and connected while you're out. Unplug it when you leave. A kettle gains nothing from being reachable.

## Where's the technical version?

[README.md](README.md) for the full story, [FINDINGS.md](FINDINGS.md) for the table of all 37 findings plus the safety issue. No proof-of-concept code is published.
