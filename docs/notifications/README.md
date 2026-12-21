# RYSEON Notifications — Developer Package V1

**Status:** design approved by Ivan Ilečić on 19 Dec 2026 and locked. Build from this package and the prototype on `main`.

**Files in this folder**

| File | What it is |
| --- | --- |
| `RYSEON_Notifications_Design_V1.pdf` | Every approved screen: in-app, Notification Center, lock screen, push, Live Activities and Dynamic Island, settings, intelligent notifications, Apple Watch and Smart Delivery. |
| `catalog.json` | The notification catalogue. For each notification it lists the rule ID, settings category, priority, surfaces, privacy, quiet-hours behaviour, English template, actions and deep link. It also holds the Live Activities and the 15 settings categories. |
| `README.md` | This document: behaviour, visual rules, the delivery engine and platform notes. |

**Prototype:** https://sportynx.github.io/sportynx-ryse-prototype-/ (source `src/prototype.html`, search for `Notifications (Design V1`).

---

## 1. Principles

- **Minimum input, maximum intelligence.** Notify only when it changes what the athlete should do today.
- **Never flood.** The athlete gets at most 4 routine notifications a day, and nothing during quiet hours (22:00–07:00).
- **Advice, never blame.** Write "A short break now helps tomorrow's session", never "You were on your phone too much".
- **Never diagnose.** Health messages are check-ins and reminders of a confirmed plan. Health Override (Master Spec §05) ranks above every other rule.
- **Private by default.** Health, injury and illness never show details on a locked phone or on the Watch unless the athlete turns that on.
- **Visual consistency.**
  - Outside the app, every notification is dark anthracite.
  - Inside the app, the banner contrasts with the app theme.
  - Use one big number, at most two lines of text and blue details.
  - Never use drawn video thumbnails.

## 2. Surfaces and visual rules

| Surface | Rule |
| --- | --- |
| **In-app banner** | Drops in under the Dynamic Island for 4.5 s. Swipe up to dismiss; tap to open the related screen. Shows the R icon, the title, one or two lines, the time `now` and one action. Only one banner at a time; anything else waits in the Notification Center. |
| ↳ App in dark mode | Background `#F5F7FB`, text `#14161B`, secondary text `#3A3F4B`. The time and the action are blue `#2F6BFF`. |
| ↳ App in light mode | Background `#14161B`, text `#F5F7FB`. The time is `#9DB8FF`; the action stays blue. |
| **Notification Center** | Opens from three places: (1) the bell on the Club Video screen, (2) a banner, (3) a push. Home has no bell. Layout: title "Notifications" with "Mark all read"; filter chips (All, Unread, Club & Coach, Training, Health & Recovery, RYSEON Intelligence); a **Needs you** group (only items with an action, unread); then Today and Yesterday. A read item loses its blue dot but keeps its place. |
| **Club Video bell** | Top right of the Club Video screen, replacing search on that screen. The badge shows the number of unread notifications that arrived today. With none, the bell has no badge and is dimmed. Club Video stays the priority screen: Home → club button (with its count) → Club Video. |
| **Lock screen card (expanded push / Live Activity)** | Anthracite card `rgba(11,12,16,.94)` with a 1 px `rgba(255,255,255,.08)` border. Small kicker in light blue, RYSEON wordmark top right, one big number (Archivo 700), a short title (Manrope 500, 17 px) and at most one progress or phase bar. Nothing else. |
| **Lock screen widgets** | Small, monochrome, refreshed on the system budget. Used for readiness, sleep, next event and water. |
| **Push** | One template for all scenarios: icon, title, one line, at most 2 actions. Several club events become one grouped push. |
| **Dynamic Island** | Black background, blue ring or progress, one number. Compact, minimal and expanded forms as in the PDF. |
| **Apple Watch** | Short look shows the icon and title. Long look shows the full text and up to 2 actions. Live Activities appear in the Smart Stack. Health items stay generic. Match Day is laid out like Hydration check: opponent, time to kick-off, bar, next step. |

**Design tokens**

- Background: `#03050A` / `#060B18`
- Cards: anthracite `#0B0C10` to `#14161B`
- Accent: SportynX blue `#2F6BFF`; light blue `#6F98FF` / `#9DB8FF`
- Text: `#F5F7FB`; grey text `#B8C0CF`
- Red: only for genuine warnings
- Fonts: Archivo for numbers and uppercase titles, Manrope for everything else

## 3. Catalogue

`catalog.json` holds 28 notifications:

- **N01–N25** from the Master Specification V1.0
- **N22e** Evening review
- **X01** Evening wind-down
- **X02** Screen-time balance

Each entry carries the rule ID, its settings category, priority, whether it counts against the daily cap, quiet-hours behaviour, privacy, surfaces, an English template, actions, a deep link and its skip condition.

The health details H01–H20 and the intelligence analyses I01–I15 are defined in the Master Specification. Every health item uses `privacy: generic_when_locked`.

**Template rules**

- Every text has a variant without `{firstName}` and a variant without `{count}`.
- Rotate variants so the same sentence is not repeated within 7 days.
- Times and numbers are formatted for the athlete's locale. The prototype supports 24 languages, including Arabic RTL.

## 4. Smart Delivery engine

Every candidate notification goes through the same pipeline, in this order:

```
candidate
  → 1. Health Override & safety      (active illness / injury / rehab → suspend performance & motivation items)
  → 2. Settings                      (push on? category on? type on? frequency level?)
  → 3. Skip-if-done                  (already logged / synced / cancelled → drop)
  → 4. Context                       (in training, match, school hours, quiet hours 22:00–07:00 → hold)
  → 5. Merge & group                 (same category within 60 min → one notification; small items → next briefing)
  → 6. Daily cap                     (P3–P5 share 4 a day; P0–P2 never count)
  → 7. Device                        (Watch when worn and iPhone locked, otherwise iPhone; never both)
  → deliver | hold(until) | merge(into) | drop(reason)
```

- **Log every decision** with a reason code (for example `held.quiet_hours`, `merged.briefing`, `dropped.already_logged`), so the team can tune the rules and QA can test them.
- **Make every threshold server config:** cap, quiet hours, merge window, lead times.
- **Under-18 athletes:** stricter quiet hours, and no performance pressure (Master Spec §06).

**Priorities**

| Level | Covers |
| --- | --- |
| P0 | Safety and account security. Always delivered, even in quiet hours. |
| P1 | Real schedule changes and match day. |
| P2 | Club and coach tasks, live content. |
| P3 | Intelligence, briefing, plans. |
| P4 | Routine logs and check-ins. |
| P5 | Education, motivation, achievements. |

**Frequency setting**

| Setting | What is sent |
| --- | --- |
| Essential | P0–P2 only. |
| Balanced (default) | P0–P2, plus up to 4 routine notifications a day. |
| Everything | Everything, still grouped and never in quiet hours. |

The example day in the PDF (section 9) is the reference test case: 12 candidates, 6 delivered.

## 5. Intelligent notifications

**Evening wind-down (X01)**

- Sent 60 minutes before the athlete's sleep plan, at most once an evening, always before quiet hours begin.
- The sleep plan comes from what the athlete enters, or from Apple Health / Health Connect when the athlete allows it.
- Two choices:
  - Athlete meditation, 10 min
  - Read football literature, 15 min
- The meditation and reading content is RYSEON's own and is served from the RYSEON backend.

**Screen-time balance (X02)**

- At most once a day. Never during training, match or school hours.
- Requires permission:
  - **iOS:** Screen Time API (`FamilyControls` + `DeviceActivity`). Register a `DeviceActivityMonitor` threshold event. The app learns only that a limit was passed, never which apps were used or the full screen-time report.
  - **Android:** `PACKAGE_USAGE_STATS` (Usage Access).
- Without permission, this notification does not exist.

## 6. Settings (Profile → Settings → Notifications)

The screen keeps the existing Settings style and the Account & security row, which is always on. On top of that it has:

- a summary card with the Push notifications switch
- the How often control: Essential / Balanced / Everything
- **Delivery:**
  - Quiet hours 22:00–07:00
  - Health details on lock screen (default off)
  - Live Activities
  - Apple Watch
- **Categories:** the 15 categories, each with its own page, an on/off switch and a switch per notification type
  - Calendar & Match Day also links to the existing Match preparation page

**Data model**

```json
settings.nx = {
  "push": true, "freq": "bal", "lock": false, "live": true, "watch": true,
  "cat":  { "<categoryId>": false },
  "type": { "<categoryId>.<index>": false }
}
```

- Missing keys mean **on**.
- Store this data model on the server. The engine reads it.

## 7. Platform implementation

**iOS**

- **Push:** APNs. Register a `UNNotificationCategory` per action set, for example `HYDRATION` (+250 ml) and `WINDDOWN` (2 options).
- **Expanded card:** a Notification Content Extension draws the anthracite card.
- **Service Extension:** localises text and builds the generic version for health items.
- **Quick actions:** use App Intents (iOS 17+). Example: +250 ml logs water without opening the app.
- **Live Activities (ActivityKit):** `TrainingActivity`, `MatchDayActivity`, `RehabActivity`.
  - Up to 8 h active plus 4 h on the lock screen.
  - The update payload is limited to 4 KB.
  - Updates arrive via push (`apns-push-type: liveactivity`).
  - Compact, minimal and expanded layouts are as in the PDF.
- **Widgets:** WidgetKit lock-screen accessory widgets (inline, circular, rectangular) for readiness, sleep, next event and water.
- **Apple Watch:** watchOS receives forwarded notifications automatically. Custom long-look layouts and the Match Day / Hydration screens use a WatchKit notification scene. Live Activities appear in the watchOS 11 Smart Stack.
- **Permission:** ask in onboarding after the athlete has seen the value (not on first launch). If the athlete declines, keep everything in-app.

**Android**

- Create a notification channel per settings category (15), plus `account_security`, which cannot be disabled in the app.
- From Android 13, request `POST_NOTIFICATIONS`.
- Android 16 Live Updates (`ProgressStyle` + status-bar chip) for training, match day and rehab.
- Wear OS is **not** in the first version.

**Deep links**

- Every notification opens its exact screen. The deep links are listed in `catalog.json`.
- Opening a notification marks it read in the Notification Center on every device.

## 8. What the prototype already shows

These parts are in `src/prototype.html`, so they can be tapped through on the phone:

- **In-app banner** on Home, once per app session, 2.6 s after Home opens. The time of day decides which one: morning briefing, club video, evening review or wind-down.
- **Club Video bell** with today's count, which opens the Notification Center.
- **Notification Center:** filters, Needs you, Mark all read, and actions that open the Briefing / Evening Review / Wind-down / Screen-break sheets.
- **Notification settings:** the full new structure (summary, frequency, delivery, 15 categories with type switches).

Not in the web prototype, because it is native or server work:

- lock screen and push
- Live Activities and Dynamic Island
- widgets
- Apple Watch
- the Smart Delivery engine

For these, use the PDF.

## 9. QA checklist

- [ ] No routine notification between 22:00 and 07:00. P0 still arrives.
- [ ] No more than 4 routine notifications in a day on Balanced.
- [ ] A water, sleep or training reminder is cancelled if the item is already logged or synced.
- [ ] Health items show generic text on the lock screen and the Watch while "Health details on lock screen" is off.
- [ ] Turning off a category or type stops it on every surface, including the Watch.
- [ ] With active illness or injury, motivation, streak and extra-training items are suspended (Health Override).
- [ ] The in-app banner is white in the dark app and anthracite in the light app. Everything outside the app is anthracite.
- [ ] The Club Video bell count equals the unread notifications that arrived today. With zero, there is no badge.
- [ ] Every text works without a first name and without a count, in all 24 languages, including RTL.
- [ ] A notification arrives on only one device (Watch or iPhone).

## 10. Decisions on record (19 Dec 2026)

- **Quiet hours:** 22:00–07:00.
- **Wear OS:** not in V1.
- **Light mode:** exists in Profile → Settings, and the banner follows it.
- **Sleep data:** entered by the athlete, or from Apple Health depending on the wearable and permissions.
- **Meditation and reading content:** provided by RYSEON from its own backend.
- **Notification Center entry:** through the Club Video bell. There is no bell on Home.
