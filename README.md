# Alarms & Reminders for Home Assistant

Voice alarms and reminders for Assist voice devices (ESPHome satellites, Voice PE, Echo Dots running EchoLocal, and others). Ask your assistant to set as many as you like, one time or repeating, and manage them from the Home Assistant UI too.

- **Alarms:** "Set an alarm for 7 AM" sets a one-time alarm. "Wake me up at 7 every weekday" sets a recurring one. The reply always says which it is and which room it will ring in.
- **Reminders:** "Remind me to call the vet on Friday at 3" is spoken on the voice device and sent to your phone. If you don't give a time, it asks.
- **Wake-up alarms:** volume and lights ease up over 10 minutes, with lights going to full brightness, white.
- **Skip without deleting:** "Skip tomorrow's alarm".
- **Vacation mode:** "Turn on vacation mode until Sunday" keeps every alarm quiet until midnight at the end of that day. Reminders still go off. An end date is required.
- **Stop and snooze:** say "stop" on the device, press its action button, say the wake word, tap **Stop** on the alarm in Home Assistant, or tap **Stop** on the phone notification. "Okay Nabu, snooze" snoozes. It stops by itself after 10 minutes.
- **Heads-up before alarms:** every alarm first sends your phones "Alarm coming up" 5 minutes early, with **Dismiss** and **Snooze**. Dismiss skips that alarm, Snooze moves it to 9 minutes after its time. No answer and it rings as usual, so you're covered if you fell back asleep.
- **Your own sounds:** a built-in car-alarm siren, beeps and a chime, plus any audio file you upload or link.

Everything runs locally in Home Assistant. Alarms are stored by Home Assistant itself, so they survive restarts.

## How to install

1. Open **Settings › Marketplace** (called **HACS** before HA 2026.11).
2. Open the **⋮** menu and choose **Custom repositories**.
3. Paste `https://github.com/dalekcoffee/HA-Alarms-Reminders`, set the type to **Integration**, and click **Add**.
4. Search for **Alarms & Reminders** and click **Download**.
5. Restart Home Assistant (**Settings › System › ⋮ › Restart**).
6. Go to **Settings › Devices & services › Add Integration**, search for **Alarms & Reminders**, and click **Submit**.

<details>
<summary>Installing without the Marketplace</summary>

Copy `custom_components/alarms_reminders` into `/config/custom_components/` (the **File editor** or **Samba** app works), restart, then do step 6.
</details>

Needs Home Assistant 2026.10 or later.

## Set it up

Open the integration and click **Configure › Settings**:

| Setting | Default | What it does |
|---|---|---|
| Default alarm sound | Car alarm | Used when an alarm doesn't pick its own. |
| Default voice device | none | Where alarms ring when set from a dashboard or the Assist dialog. |
| Ring for | 10 min | Same as Google: it stops by itself after this. |
| Snooze for | 9 min | |
| Alarm volume | 70% | Volume while ringing. Your normal volume comes back afterwards. |
| Wake-up starting volume / ramp | 10%, 10 min | Wake-up alarms start quiet and get louder. |
| Wake-up lights | the room's lights | Leave empty to use the lights in the same room as the voice device. |
| Wake-up light ramp / brightness / colour | 10 min, 100%, 6500 K | Lights go from 1% to full, white. |
| Phones | every app phone | Pick your `notify.mobile_app_…` actions from the Home Assistant app. Leave empty to use every phone with the app. Reminders are sent here. |
| Send ringing alarms to phones | on | While an alarm rings, the phones get a notification with **Stop** and **Snooze**. It clears when the alarm ends. |
| Heads-up on the phone before alarms | on | Sends "Alarm coming up" with **Dismiss** and **Snooze** before an alarm rings. No answer = it rings as usual. Snooze alarms never get one, and an alarm with **Always ring** on never does either. |
| Heads-up how early | 5 min | |
| Only after I've stopped an alarm | off | Turn on so only alarms soon after you stopped (or dismissed) one get a heads-up. A snooze or an alarm that rang out doesn't count as a stop. |
| …for alarms within | 60 min | Counted from your last stop or dismiss, so each one starts it again. |

### Sounds

**Configure › Add a sound** lets you upload an audio file (MP3, WAV, OGG, FLAC, M4A) or paste a direct link to one. Sounds are saved under **Media › Local Media › alarms_reminders**.

YouTube and other video pages can't be linked. Downloading from YouTube now needs a JavaScript runtime that Home Assistant OS doesn't include, so it would fail most of the time. Download the audio on your computer and upload it instead.

### Voice

The tools are offered to your conversation agent (Claude, OpenAI, Ollama, and so on) automatically. Make sure the agent's **Control Home Assistant** setting is set to **Assist**.

For "stop" and "snooze" to work instantly without the LLM, turn on **Prefer handling commands locally** in your voice assistant.

Try:
- "Set an alarm for 6:30" → one time
- "Wake me up at 7 every weekday" → recurring wake-up alarm
- "Set an alarm for 9 every weekend in the bedroom"
- "Remind me to take the bins out every Sunday at 8 PM"
- "Remind me to call the vet on Friday" → "What time Friday should I remind you?"
- "What alarms do I have?"
- "Change my 7 AM alarm to 7:15"
- "Skip tomorrow's alarm"
- "Turn off my gym alarm" (keeps it, just switched off) / "Delete my gym alarm"

### In the UI

Each alarm and reminder is listed on the integration page. Use **⋮ › Edit** to change the time, days, room, sound or lights, or to skip the next one. **Add alarm** and **Add reminder** create new ones. Each also has an on/off switch. A one-time alarm stays listed until it has finished ringing, then it is removed.

For vacation mode there's a **Vacation ends** date and a **Vacation mode** switch: pick the last day, then turn the switch on. Alarms are off until midnight at the end of that day, and the switch turns itself off then. Repeating alarms pick up again the next day. One-time alarms that fall inside the vacation are dropped without ringing. Reminders aren't affected.

You also get **Next alarm** and **Next reminder** sensors, an **Alarm ringing** sensor, and **Stop alarm** / **Snooze alarm** buttons.

### Testing

- **Stop one alarm:** each alarm also has a **Stop** button next to **Test**.
- **Test a whole alarm:** each alarm and reminder has a **Test** button. On the integration page, open the alarm's device or entities, or add it to a dashboard. An alarm rings for 30 seconds on its own device, with its sound at alarm volume. The lights and the volume ramp are left out of a test. A reminder is spoken once. Stop alarm works during a test, and the alarm itself is kept.
- **Test just a sound:** **Configure › Test a sound** plays any sound once on the voice device you pick. The form stays open so you can try another.
- From automations or scripts: `alarms_reminders.test` with the alarm's switch, plus an optional `seconds`.

### Dashboard card

```yaml
type: vertical-stack
cards:
  - type: markdown
    title: Alarms & reminders
    content: >
      {% for kind in ['alarm', 'reminder'] %}
      {% for i in state_attr('sensor.alarms_reminders_next_' ~ kind, 'items') or [] %}
      {{ '🔔' if kind == 'alarm' else '📝' }} **{{ i.title }}**{{ ' (off)' if not i.enabled }}{{ ' · ' ~ i.room if i.room }}{{ ' · skipping ' ~ i.skipped | join(', ') if i.skipped }}
      {% endfor %}{% endfor %}
  - type: horizontal-stack
    cards:
      - type: button
        entity: button.alarms_reminders_stop_alarm
        tap_action: {action: toggle}
      - type: button
        entity: button.alarms_reminders_snooze_alarm
        tap_action: {action: toggle}
```

To turn alarms on and off from the dashboard, add an **Entities** card with their switches.

### Automations

Events you can trigger on: `alarms_reminders_ringing`, `alarms_reminders_stopped` (with `reason`: stopped, snoozed, dismissed or timeout; dismissed means it was stopped on the device) `alarms_reminders_reminder`, and `alarms_reminders_skipped` (an alarm dismissed or snoozed from its heads-up; `snoozed_until` is set for a snooze). Actions: `alarms_reminders.set_alarm`, `set_reminder`, `skip_next`, `delete`, `list`, `stop`, `snooze`, `vacation_on` (with `end_date`), `vacation_off`.

## Good to know

- **Stopping on Echo Dots (EchoLocal):** saying "stop" or pressing the action button cuts the sound short, and the integration takes that as a stop. The wake word also stops it, because the device starts listening. This relies on knowing the sound's length, which works for WAV, MP3, OGG, FLAC and M4A files.
- **Echo Dot action button:** a tap stops the alarm and a hold snoozes it. The integration watches the Dot's **Action button** event entity, so this works even when the Dot doesn't report the stop itself.
- **Troubleshooting a stop:** turn on **Enable debug logging** on the integration page, ring a test alarm and stop it. The log shows how long each play took and which entities were watched.
- **Phone actions:** the phone only ever shows one alarm notification: a new heads-up or ringing alarm replaces the old one. Any **Stop** or **Dismiss** stops whatever alarm is ringing, even on an older notification, and **Snooze** snoozes it. With nothing ringing, Dismiss skips the alarm its heads-up is for. These buttons need the Home Assistant companion app. On Android the notification uses an "Alarms" channel with high importance.
- **Heads-up delivery:** the heads-up uses high priority on Android and time-sensitive on iOS. If it arrives late or not at all, the alarm simply rings. Tapping Dismiss after the alarm has started stops it like the alarm's own Stop. On Android the heads-up uses an "Alarm heads-up" channel and the ringing notification replaces it.
- **Missed alarms:** a one-time alarm that should have rung while Home Assistant was off still rings if it's no more than 10 minutes late. Otherwise it's removed and logged.
- **Cloud lights** (like Govee cloud) update every 30 seconds during the ramp, so they stay within rate limits.
