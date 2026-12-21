# Samrep — a WHOOP-style app for the Noise REP band

## How it gets data (and why the band never unpairs)
Samrep does **not** connect to the REP band over Bluetooth. The band stays paired with NoiseFit, NoiseFit writes
your data into Apple Health, and Samrep reads it from Apple Health. Nothing about the Noise pairing changes.

```
REP band ──Bluetooth──▶ NoiseFit app ──▶ Apple Health ──▶ Samrep
```

## 1. Turn on Apple Health sync in NoiseFit
1. Open NoiseFit, go to Profile / Settings, then Apple Health (or "Connected apps").
2. Turn on every category: heart rate, sleep, workouts, steps, plus HRV, SpO₂ and temperature if they're listed.
3. Open the iPhone **Health** app, go to Sharing, then Apps, then NoiseFit, and check that writing is allowed.
4. Check that data is arriving: Health → Browse → Heart → Heart Rate → "Show All Data" should list NoiseFit.
   Also check whether **Heart Rate Variability** has NoiseFit data. Recovery and Stress are most accurate when it does.

## 2. Install on your iPhone
1. Unzip and open `Samrep.xcodeproj` in Xcode 16 or later.
2. Click the **Samrep** target, then **Signing & Capabilities**, and pick your Team (a free Apple ID works).
   If Xcode complains about the bundle ID, change it to something unique, e.g. `com.samarth.samrep2`.
3. Make sure **HealthKit** appears under capabilities. If it doesn't, click "+ Capability" and add HealthKit.
4. Plug in your iPhone, select it as the run destination, and press **Run** (⌘R).
5. On the iPhone, open Settings → General → VPN & Device Management and trust your developer certificate.
6. When Samrep opens, tap **Turn On All** on the Health permission screen.

On first launch Samrep automatically uses only data written by NoiseFit. You can change this under
Settings → Data sources.

## What's inside
| Feature | Where |
|---|---|
| Sleep / Recovery / Strain dials, Strain Coach, activities, key stats, coach insights | Home |
| Recovery detail: contributors vs baseline, 30-day chart | Tap the Recovery dial |
| Strain detail: HR chart, zones, cardio vs muscular, activities, calories, steps | Tap the Strain dial |
| Sleep detail: need breakdown, hypnogram, stages, efficiency, consistency, restorative | Tap the Sleep dial |
| Stress Monitor (0–3), Breathwork (Relax / Alert, saved as Mindful Minutes) | Home → Stress, or More |
| Journal (40+ behaviours, your own custom ones) and Recovery Impact | Journal tab |
| Health Monitor: vitals vs normal range | Health tab |
| Healthspan: Samrep Age, Pace of Aging, 9 metrics (unlocks after 21 recoveries) | Health tab / More |
| Trends: 1W / 1M / 6M for every metric, VO₂ max trend | Trends tab |
| Strength Trainer (sets × reps × weight → muscular load) | More |
| Sleep Planner (Peak / Perform / Get by) and wake alarm | Sleep detail / More |

All the formulas are explained in the app under More → How the scores work.

## Limits
- WHOOP doesn't publish its exact formulas, so Samrep scores follow the same inputs and patterns but won't match WHOOP number for number.
- NoiseFit doesn't send HRV to Apple Health. Samrep handles this three ways:
  1. **Automatic fallback:** Recovery uses your average sleeping heart rate (30% weight) in place of HRV, plus resting HR, sleep and the other inputs.
  2. **Morning HRV box** on Home: type this morning's HRV from NoiseFit (takes about 5 seconds). It's saved to Apple Health and used as real HRV.
  3. **Measure from the band (experimental):** a 2-minute reading of beat-to-beat intervals over the standard Bluetooth heart-rate signal. It shares the link with NoiseFit and never unpairs it. It only works if the REP band shares that signal with other apps, which it may not.
- The band's vibration can only be controlled by NoiseFit, so the Samrep alarm rings on the iPhone.
- With a free Apple ID, apps installed from Xcode expire after 7 days. Press Run again to reinstall; your data stays.

## License
MIT — see [LICENSE](LICENSE).
