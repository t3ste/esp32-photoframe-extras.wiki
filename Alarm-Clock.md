# Alarm clock

*Board feature: [Waveshare PhotoPainter and compatible boards](Board-Waveshare-and-Compatible)*

The frame can be a **bedside alarm clock**: at the set time it rings a melody on its speaker. You stop it with the **KEY button**, with a **spoken stop word**, or from the web page.

<img src="images/web-settings-alarm-clock.png" width="700" alt="The Alarm Clock tab of the web page">

> **What you need:** a frame with a **speaker** (today: the Waveshare PhotoPainter 7.3") - the release firmware already contains the feature (`alarmclock`). For the stop word also a **microphone** (`voice-stop`; the same board). Without the hardware the **Alarm Clock** tab does not appear. There is no separate "alarm firmware" to choose.

## How it works

- The alarm is **armed** when it has a schedule (one or more rules), and off when it has none.
- At the alarm time the frame wakes from deep sleep **without WiFi, picture change or calendar drawing** and only rings. A frame that is always on (USB power or deep sleep off) rings the same way.
- It rings a repeating **four-note melody** (1.2 s) followed by a 5 s pause, until the **ring duration** is over (default 60 s, up to 600 s) or you stop it.
- It has **its own volume**, an optional **volume ramp-up** (it starts quiet and gets louder over up to 120 s) and **six melodies** to choose from. Chimes' volume and quiet hours never apply to the alarm: **it always rings**.
- The clock must be right: it is set through WiFi/NTP at least once.
- In the same minute, the alarm comes **before** an Agenda schedule and the photo rotation ([Schedules in depth](Schedules-in-Depth)).

## Stopping a ringing alarm

| How | Details |
|---|---|
| **KEY, short press** | Stops the alarm. That press does not change the picture. Always works |
| **Stop word** | Say your taught word in a pause between the melodies |
| **Web page** | The *Stop* button under *Try the alarm* (for a test ring) |
| **Time** | It ends by itself after the ring duration |

## Set the alarm on the frame's buttons (no app needed)

One alarm time, ringing **Monday to Friday**. Other days: the web page or Telegram.

1. **Hold KEY for 3 s.** A short beep sounds while you hold it (let go now), then two quick beeps confirm the setting mode. The time starts at 00:00.
2. **BOOT, short press: hour +1** (0-23, wraps). The frame beeps the hour: hour 0 = one long low tone; hours 1-11 = that many high beeps; 12 = twelve beeps, 13 = one lower beep ... 23 = eleven lower beeps.
3. **KEY, short press: minutes +10** (:00, :10 ... :50). :00 = one long high tone, otherwise one beep per ten minutes (three beeps = :30).
4. **Hold KEY for 3 s again to confirm.** A low-short / high-long tone means *armed*; the frame goes back to sleep.
5. **Do nothing for 10 s** and the edit is thrown away **and the alarm is disarmed** (high-short / low-long tone).

Outside this mode the buttons keep their normal jobs (KEY short: next picture; BOOT long: hotspot). With Telegram: `/alarm_cron 0 7 1-5` (minute hour weekdays) and `/alarm_off`.

## Set it in the web page

*Settings → Alarm Clock*:

| Control | What it does |
|---|---|
| **Alarm armed** | Off clears the schedule; on needs a schedule rule |
| **Schedule** | Times and weekdays - the same schedule editor as Auto Rotate ([cron help](Schedules-in-Depth#how-a-time-is-written)) |
| **Ring duration** | How long it rings if not stopped (1-600 s) |
| **Alarm tone** | Six melodies (the default is a classic G-C-E-C) |
| **Volume** | 10-100 % of the alarm's own volume (quiet below about 40 %, distorted above about 90 %) |
| **Volume ramp-up** | Seconds until full volume: 0 = off; 20-60 s is usually enough. Keep the ring duration longer than the ramp |
| **Try the alarm** | **Ring now** rings with the current settings (including the stop word), **Stop** ends it |

Schedule, armed switch, duration, tone, volume and ramp-up are saved with **Save**; the voice controls act at once.

## Stop by voice

The frame learns a **short word** from you ("Stop", "Ruhe" ...). While the alarm rings it listens **only in the pauses between the melodies** (the speaker would drown your voice otherwise) and stops when it hears the word.

- **Nothing is recorded or sent anywhere.** Only a small pattern of the word's sound is stored on the frame, no audio.
- It recognises **your** voice and pronunciation, not just the word: teach it yourself, in the room you will use it in, quiet and close to the frame.
- Use one short word (under 1.5 s), a distinctive one. Words that sound alike are rejected.
- If no word is taught, the switch is off or the microphone cannot be opened, the alarm rings as usual - **KEY always works**.
- It is not perfect: if the frame misses the word, say it again in the next pause (they come every ~6 s).

### Teaching it (card *Stop by voice*)

1. **Teach n/5** - press it, then say the word within 3 s. *Word added* confirms. Repeat up to five times; **about four examples, spoken a little differently (faster / slower), give the best result.**
2. **Test** - listens for 10 s and reports how many utterances it heard and how often it recognised the word. Say the word and a few other words: only the word should count.
3. **Stop the ringing alarm with the stop word** - the switch (enabled after the first example).
4. **Detection threshold** - how close a spoken word must be to a taught example (smaller = stricter). **Automatic** derives it from how much your examples differ; switch it off to set it with the slider (run *Test*, read the *best distance*, put the threshold a little above).
5. **Forget** - deletes all examples (start again with a new word).

<details>
<summary><b>The microphone tools</b></summary>

*Live level* shows bars for both microphones with the noise floor and the threshold (the frame stays awake while it is on). *Log level* writes the level to the debug log for 15 s. *Self-test* plays tones and checks that the microphone hears them. A running test or *Teach* stops when an alarm starts: the ringing alarm always has priority.

> 🔒 These switch the microphone on briefly. **No audio is ever served** - the answers are numbers - but a level tells whether someone is talking in the room. Set a [device password](Security-and-Privacy) if other people can reach the frame's web page.

</details>

<details>
<summary><b>Troubleshooting</b></summary>

- **No Alarm Clock tab** - the firmware has no `alarmclock` option or the board has no speaker. Flash a release.
- **No "Stop by voice" card** - the board has no microphone.
- **The word is not recognised** - *Forget* and teach again (four examples, near the frame), check with *Test*, look at the noise with *Live level*. A very loud room or a mumbled word is hard.
- **The alarm did not ring** - it needs a schedule (*armed*), a speaker and the right time.
- **The alarm rang and the picture did not change** - by design.

</details>

---

**Next:** [Chimes](Chimes) · [Board features](Board-Waveshare-and-Compatible) · [Troubleshooting](Troubleshooting-and-FAQ)
